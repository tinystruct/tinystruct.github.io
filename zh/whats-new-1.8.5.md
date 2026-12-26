# tinystruct 1.8.5 新特性

本文档介绍 tinystruct 1.8.5 版本的变更。这是一个性能版本，`Builder` 与 `Builders` 的 JSON 解析速度提升约五倍：数字解析不再抛出异常，`parseStrict` 在一次遍历中完成校验与构建。

1.8.5 没有 API 或行为变更。无论输入是否合法，`parse` 与 `parseStrict` 返回的结果和错误信息都与 1.8.4 相同。

历史版本变更请参阅 [1.8.4 新特性](whats-new-1.8.4.md) 与 [1.8.3 新特性](whats-new-1.8.3.md)。

---

## 1.8.5 亮点

### 1. 无异常的数字解析（`Builder`）

- **每个数字只扫描一次**：一次扫描即可检查记号的格式、区分整数与小数，然后只解析一次。1.8.4 依次尝试 `Integer.parseInt`、`Long.parseLong` 和 `BigDecimal`，每次失败都要捕获 `NumberFormatException`，因此每个 `long` 会抛出一次异常，每个小数会抛出两次。在数字密集的文档中，这些异常的开销超过了解析其余部分的总和。
- **数值类型保持不变**：在 `int` 范围内返回 `Integer`，在 `long` 范围内返回 `Long`，否则返回 `BigDecimal`。前导零、非 ASCII 数字（`Character.isDigit`）以及宽松模式 `parse()` 保留为文本的记号，行为均与 1.8.4 一致。
- `parse()` 与 `parseStrict()` 都使用新的数字解析器。

### 2. 单遍 `parseStrict`（`Builder` 与 `Builders`）

- **校验与构建同步进行**：`parseStrict` 现在在同一遍中完成 RFC 8259 校验和文档构建。1.8.4 会先校验文本，再用宽松解析器重新解析一遍。
- **合法 JSON 的结果与 `parse()` 相同**：生成相同的 `Builder`/`Builders` 结构、数值类型、键顺序以及 `getClosedPosition()`。
- **全有或全无**：只有整段文本都被接受时，目标 `Builder` 或 `Builders` 才会被修改。根节点的成员或元素先被收集，最后一次性加入。
- **深层输入不会栈溢出**：解析器采用迭代方式并维护自己的容器栈，深度嵌套的输入不会导致线程栈溢出。`maxDepth` 限制依然有效。
- **错误信息不变**：错误信息及其位置与 1.8.4 相同。超出 `BigDecimal` 范围的合法数字依旧在语法检查之后才报告。

```java
Builder body = new Builder();
body.parseStrict(json);          // 一次遍历完成 RFC 8259 校验与构建

Builders items = new Builders();
items.parseStrict(jsonArray, 64); // 可选的深度限制，取值 1 到 1000
```

### 3. 基准测试

在 HttpArena JSON 语料（4,096 个请求体，平均 13 KB）上测得的单次请求耗时：

| 方法 | 1.8.4 | 1.8.5 |
|------|-------|-------|
| `parseStrict` | 1,150 µs | 210 µs |
| `parse`（宽松模式） | 1,035 µs | 214 µs |

与 1.8.4 的一致性已在 114,944 个输入（语料、边界用例以及单字符变异）上验证，覆盖两种根类型和两种深度限制，结果没有任何差异。

---

### 升级到 1.8.5

在项目的 `pom.xml` 中更新依赖版本：

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.5</version>
</dependency>
```

随后运行 `bin/dispatcher update` 重新生成 `bin/dispatcher` / `bin/dispatcher.cmd`，或删除旧脚本后执行：

```bash
java -cp <tinystruct-1.8.5.jar路径> org.tinystruct.system.Dispatcher --version
```

如果从 1.8.3 或更早版本升级，请先阅读 [1.8.4 的行为变更](whats-new-1.8.4.md#行为变更)。
