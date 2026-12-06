# tinystruct 1.8.0 新特性

本文档介绍 tinystruct 1.8.0 版本的变更，聚焦于安全加固（SQL 标识符、XML 解析、模板转义与会话）、按请求资源上限、数据层修复以及可靠的 `sql-execute` 脚本执行。

1.8.0 调整了若干默认行为，升级前请先阅读[行为变更](#行为变更)。

历史版本变更请参阅 [1.7.40 新特性](whats-new-1.7.40.md) 与 [1.7.39 新特性](whats-new-1.7.39.md)。

---

## 行为变更

- **模板默认转义**: 所有模板变量的值都会进行 HTML 转义。应用自身生成或已净化的标记可用 `HtmlVariable` 包装后原样输出。切勿包装请求参数或其他用户输入。
- **仅接受服务器签发的会话 ID**: 客户端自行指定的会话 ID 会被拒绝，服务器会签发新的 32 位十六进制 ID。权限级别变化时（例如登录）请调用 `request.regenerateSession()`（或 `SessionManager.regenerateSession(oldId)`）。
- **请求体大小上限**: 超过 `default.http.max_content_length`（默认 `4194304` 字节，即 4 MB）的请求体将返回 HTTP 413。
- **错误状态码**: 参数格式错误返回 400 而非 500，Action 设置的状态码会被保留。在 `system.environment=development` 之外，5xx 响应体统一为 `Internal Server Error`，完整错误仍会写入日志。
- **配置需显式保存**: `Settings.set()` 与 `remove()` 只修改内存中的值，需调用 `saveProperties()` 写入文件，写入过程是原子的。
- **SQL 标识符白名单**: 表名、列名与 `ORDER BY` 标识符在所有边界处由 `SQLIdentifier` 校验，以往把任意文本当作标识符传入的代码可能会被拒绝。`setRequestFields` 接受普通列、`COUNT(*)` 等简单聚合以及 `AS` 别名。
- **CLI 退出码**: CLI Action 失败时 `bin/dispatcher` 以状态码 1 退出，以往忽略失败的脚本与 CI 任务现在会感知到失败。

## 1.8.0 亮点

### 1. SQL 注入防护

- **`SQLIdentifier` 白名单**: `requireTable`、`requireColumn`、`requireOrderTerm` 与 `requireProjection` 依据已映射的列校验标识符，遵循 OWASP 对无法参数化绑定的标识符的建议。
- **纵深防御**: 保留 `SQLInjectionDetector` 作为第二道检查。
- **SQL Server 参数化插入**: SQL Server 仓储现在以参数方式绑定值。

### 2. `sql-execute` 脚本

- **遇错即停**: 脚本在第一条失败的语句处停止，并报告 `Statement N failed: ...` 及语句预览。已执行的语句保持提交。
- **查询输出结果行**: 脚本或 `--sql` 中的 `SELECT` 语句会打印结果行与 `R row(s) returned`，格式与 `sql-query` 相同。
- **`SQLScriptSplitter`**: 正确拆分包含块注释、行尾 `--` 注释、`"..."` 与反引号标识符、`$$`/`$tag$` 函数体、多行字符串以及 MySQL `DELIMITER` 段的脚本。
- **连接前校验**: `--sql-file` 不存在或缺少参数时，在打开数据库连接之前即报错。

### 3. XML 与模板加固

- **XXE 防护**: 所有 `Document` 解析入口均禁用外部实体，仅解析内置 DTD。
- **Host 头校验**，并在每个 HTTP 请求前后清理请求级模板变量。

### 4. 按请求状态上限

- **Container**: 改为无锁 `ConcurrentHashMap` 并批量执行 LRU 淘汰，上限由 `-Dtinystruct.container.max` 设置（默认 10000 条）。
- **HTTP 服务器**: 有界线程池（`default.server.threads.max`，默认 200）、请求语言白名单，SSE 客户端断开时注销、关闭服务器时统一关闭。
- **ActionRegistry**: 以写时复制的 Action 列表与按分组的原子注册替代 `synchronized`。

### 5. 数据层修复

- `DatabaseOperator` 关闭其打开的所有语句并恢复 catalog，异常中保留 SQL 根本原因。
- `ConnectionManager` 会跳过失效的池化连接，直到取得有效连接。
- 查询条件不再被转为小写。

### 6. Dispatcher

- 当 `JAVA_HOME` 与 `PATH` 中都没有可用 JDK 时，`bin/dispatcher` 与 `bin/dispatcher.cmd` 会使用项目根目录下的 `jdk-17`，或将 Adoptium Temurin 17 下载到项目根目录。

---

### 升级到 1.8.0

在项目的 `pom.xml` 中更新依赖版本：

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.0</version>
</dependency>
```

然后对照[行为变更](#行为变更)检查项目，尤其是通过变量输出 HTML 的模板，以及依赖 dispatcher 退出码的脚本。