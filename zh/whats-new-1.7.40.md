# tinystruct 1.7.40 新特性

本文档介绍 tinystruct 1.7.40 版本的变更，聚焦于 AI 编程助手集成、基于 Git 历史的默认应用版本自动递增、API 现代化以及异常处理可靠性改进。

历史版本变更请参阅 [1.7.39 新特性](whats-new-1.7.39.md) 与 [1.7.38 新特性](whats-new-1.7.38.md)。

---

## 1.7.40 亮点

### 1. AI 编程助手指南自动生成与 `bin/dispatcher agents`

- **自动初始化项目指南**: 当 `bin/dispatcher` 在包含构建文件（`pom.xml`、`build.gradle`、`build.gradle.kts`、`settings.gradle` 或 `settings.gradle.kts`）的项目根目录中运行时，若缺失以下 AI 编程助手文件会自动生成（不会覆盖已有文件）：
  - `AGENTS.md` — 适用于 Codex、Cursor、Copilot、Gemini CLI、Kiro 等工具的跨平台项目指南
  - `CLAUDE.md` — 为 Claude Code 引入 `@AGENTS.md`
  - `.agents/skills/tinystruct-patterns/` 与 `.claude/skills/tinystruct-patterns/` — 内置的 `tinystruct-patterns` 技能及其 `references/` 参考文档
- **显式 `agents` 命令**: 新增 `bin/dispatcher agents [--force]` CLI 命令，支持按需生成或使用 `--force` 强制覆盖现有指南与技能文件。
- **关闭开关**: 可在 `application.properties` 中设置 `default.generate.agent_files=false`，或通过系统属性 `-Dtinystruct.agent.files=false` 禁用自动生成。

### 2. 基于 Git 历史的默认 `Application.version()` 自动递增

- **`AbstractApplication.version()` 默认实现**: 继承 `AbstractApplication` 的应用不再需要手动重写 `version()` 方法。
- **构建期版本生成**: `ApplicationVersionGenerator` 在 Maven `process-classes` 阶段基于 Git 提交历史生成 `META-INF/tinystruct-versions.properties`，供运行时自动读取版本号。

### 3. API 现代化与过时 API 清理

- **JJWT 0.13.0 编解码器重构**: 移除 `JWTCodec`，拆分为继承 `io.jsonwebtoken.io.AbstractSerializer` 的 `JWTSerializer` 与继承 `io.jsonwebtoken.io.AbstractDeserializer` 的 `JWTDeserializer`，并通过 `META-INF/services/io.jsonwebtoken.io.Serializer` 与 `META-INF/services/io.jsonwebtoken.io.Deserializer` 注册。
- **Lettuce 7.9.0 认证更新**: 更新 `DistributedRedisLock` 使用 `RedisURI.Builder.withAuthentication(...)`，替换已过时的 `RedisCredentialsProvider` 与 `RedisURI.setCredentialsProvider(...)`。

### 4. MCP 工具执行与 Schema 校验加固

- **重载绑定与调用分离**: 在 `MCPServer` 中将 `MCPTool.ToolMethod` 拆分为 `bind()` 与 `invoke()`，确保运行时异常直接返回而不会误重试其他重载方法。
- **按参数名绑定**: 在 Maven 编译配置中启用 `-parameters`，使 MCP 工具参数可按 `@Argument` 键名绑定，不受声明顺序影响。
- **Schema 校验与访问控制加固**: 新增 `SchemaGenerator.stringList()` 以兼容内存中的 `String[]` 与 JSON 解析得到的 `Builders`，完整校验 `required` 与 `enum` 约束；将 `SchemaGenerator.generateSchema(Class)` 限制为公开的 `@Action` 方法并保持 Java 访问权限检查；在 `MCPTool.executeLocally()` 中增加 `MCPClient` 远程回退支持。

### 5. 缺陷修复与稳定性

- **保留原始异常原因**: 修复了 `SQLiteGenerator` 与 `Watcher` 中构造 `ApplicationException` 时误传 `e.getCause()` 而非 `e` 的问题，确保保留完整的原始异常链。

---

### 升级到 1.7.40

在项目的 `pom.xml` 中更新依赖版本：

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.7.40</version>
</dependency>
```
