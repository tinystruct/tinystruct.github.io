# tinystruct 1.8.2 新特性

本文档介绍 tinystruct 1.8.2 版本的变更，聚焦于更快的请求分发与路由匹配、面向无状态 API 的可选共享应用实例（`setSharedInstance(true)`）以及核心运行时改进。

严格符合 RFC 8259 的 JSON 解析（`parseStrict`）不属于 1.8.2，而是在 1.8.3 中发布，详见 [1.8.3 新特性](whats-new-1.8.3.md)。

历史版本变更请参阅 [1.8.1 新特性](whats-new-1.8.1.md) 与 [1.8.0 新特性](whats-new-1.8.0.md)。

---

## 1.8.2 亮点

### 1. 更快的请求分发与路由匹配

- **预适配的 `Action` 调用**：`org.tinystruct.application.Action` 在注册阶段预适配 `MethodHandle.invokeExact` 句柄并对参数类型进行预分类，降低每次请求的反射与参数绑定开销。
- **更清晰的 HTTP 错误语义**：参数转换失败继续映射为 `400 Bad Request`，而 Action 方法自身抛出的异常保持为 `500 Internal Server Error`。
- **`ActionRegistry` 快速路径**：新增静态路径与整数后缀快速匹配路径，直接从命中的路由提取参数，且始终返回副本；调用 `setPathRule` 时会自动重新计算匹配模式与快速路径。
- **更快的 `Mode.fromName`**：为按名称解析 `Action.Mode` 增加快速路径。

### 2. 可选共享应用实例（`setSharedInstance(true)`）

- **无状态应用零克隆分发**：默认情况下，每个会话（及语言环境）都会获得一份独立的应用实例克隆。对于无状态 API 应用（通常设置了 `setTemplateRequired(false)` 且不在实例字段中保存每请求/每用户状态），现在可以在 `init()` 中调用 `setSharedInstance(true)`。
- **行为与线程安全**：开启后（`isSharedInstance() == true`），与应用自身语言环境匹配的请求将直接在唯一的已注册实例上执行，省去每次请求的克隆与缓存查找开销。由于所有并发请求共享该实例的字段，请通过 `getContext()`（线程局部）或会话读取请求级数据。
- **有界 `Locale` 缓存**：`AbstractApplication` 对解析后的 `Locale` 实例进行有界缓存，避免重复的正则拆分与 `Locale.Builder` 分配。

```java
public class ApiApp extends AbstractApplication {
    @Override
    public void init() {
        setTemplateRequired(false);
        setSharedInstance(true);
    }

    @Action("health")
    public String health() {
        return "ok";
    }
}
```

### 3. JSON 序列化与核心运行时改进

- **`Character` 与嵌套数组序列化**：`Builder` 现在会将 `Character` 元素及嵌套数组正确序列化为合法 JSON。
- **延迟生成 `ApplicationContext` ID**：新增 `ApplicationContext.setIdSupplier(Supplier<String>)`，将上下文 ID 的生成延迟到首次访问，并在所有 `Map` 视图（`get`、`containsKey`、`keySet`、`values`、`entrySet`、`size` 等）中保持一致。
- **完整的 `Settings.version()` 变更追踪**：新增 `Settings.version()` 追踪每一次内存配置变更，包括通过 `getProperties()` 进行的直接修改。

---

### 升级到 1.8.2

在项目的 `pom.xml` 中更新依赖版本：

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.2</version>
</dependency>
```

随后运行 `bin/dispatcher update` 重新生成 `bin/dispatcher` / `bin/dispatcher.cmd`，或删除旧脚本后执行：

```bash
java -cp <tinystruct-1.8.2.jar路径> org.tinystruct.system.Dispatcher --version
```
