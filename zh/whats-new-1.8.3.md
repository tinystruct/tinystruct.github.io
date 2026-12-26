# tinystruct 1.8.3 新特性

本文档介绍 tinystruct 1.8.3 版本的变更，聚焦于支持零拷贝输出的 `ByteBuffer` 响应写入、`Builder` / `Builders` 中更快的 JSON 序列化、`StringUtilities` 中无分配的 JSON 字符串转义快速路径，以及可选的严格 RFC 8259 JSON 解析（`parseStrict`）。

历史版本变更请参阅 [1.8.2 新特性](whats-new-1.8.2.md) 与 [1.8.1 新特性](whats-new-1.8.1.md)。

---

## 1.8.3 亮点

### 1. `ByteBuffer` 响应写入（`Response`、`ServerResponse`、`HttpServer`）

- **新增 `Response.writeAndFlush(ByteBuffer)` 方法**：在 `org.tinystruct.http.Response` 接口中新增默认方法 `writeAndFlush(ByteBuffer buffer)`，写入完成后将缓冲区位置推进至 `limit`。基于 NIO 或 Netty 的响应实现可覆盖该方法以避免中间 `byte[]` 拷贝，而自定义 `Response` 实现会自动回退到 `writeAndFlush(byte[])`（并安全处理 `null` 或空缓冲区）。
- **`ServerResponse` 零拷贝堆写入与分块直接缓冲区写入**：`org.tinystruct.http.ServerResponse` 覆盖了 `writeAndFlush(ByteBuffer)`，对堆缓冲区（`buffer.hasArray()`）直接从底层数组写出而无需复制，对直接缓冲区或只读缓冲区按 8 KB（`8192` 字节）有界分块写出。
- **`HttpServer` 原生支持返回 `ByteBuffer`**：`org.tinystruct.system.HttpServer` 的 `handleRequest` 与 `handleDefaultPage` 现可直接识别 `@Action` 方法返回的 `ByteBuffer`（以及默认页的 `byte[]`），直接调用 `response.writeAndFlush(...)` 输出，不再经过 `String` 转换或强制覆盖为 `text/html` 的 `Content-Type`。

```java
@Action("binary")
public ByteBuffer binary() {
    // 如有需要可先在 response 上设置 Content-Type
    return ByteBuffer.wrap(payloadBytes);
}
```

### 2. 更快的 JSON 序列化（`Builder` 与 `Builders`）

- **单一共享 `StringBuilder` 序列化嵌套结构**：`Builder` 和 `Builders` 现通过包级私有方法 `append(StringBuilder)` 将嵌套的 `Builder` 对象、`Builders` 列表和嵌套数组直接写入同一个共享 `StringBuilder`，避免在每一层嵌套都分配临时 `String`。
- **保留子类 `toString()` 覆盖语义**：通过精确类型检查（`value.getClass() == Builder.class` / `Builders.class`），确保重写了 `toString()` 的子类依然走 `toString()` 分支。
- **降低内存分配与反射开销**：`Integer` 和 `Long` 值直接通过 `StringBuilder.append(int)` / `append(long)` 写入，避免创建临时字符串；`Object[]` 数组直接按索引访问，免去 `java.lang.reflect.Array` 的反射开销（基本类型数组继续使用 `Array.get`）；单值 `Builder.toString()` 直接返回格式化结果而不分配缓冲区。

### 3. JSON 字符串转义快速路径（`StringUtilities.escape`）

- **零分配直通路径**：`org.tinystruct.system.util.StringUtilities.escape(String)` 现会先扫描首个需要转义的字符（`c < 0x20`、`"` 或 `\`），若无需转义则直接返回原 `String`，彻底消除常规 JSON 键名与普通字符串的内存分配。
- **高效前缀复制**：需要转义时，通过单次 `buffer.append(raw, 0, first)` 复制无需转义的前缀，并使用更合理的初始容量 `StringBuilder(len + 16)`。

### 4. 严格符合 RFC 8259 的 JSON 解析（`parseStrict`）

- **`Builder` 与 `Builders` 新增严格模式**：提供 `parseStrict(String)` 与 `parseStrict(String, int maxDepth)`，在构建解析结果前先通过单次迭代校验器（`StrictStruct`）按 RFC 8259 语法校验不可信 JSON 文本。
- **安全的失败语义**：遇到尾随逗号（`{"a":1,}`）、缺失数组元素（`[1,,2]`）、非法字面量（`[tru]`）、根节点后的多余内容或超过 `maxDepth`（默认 `1000`，允许范围 `1`–`1000`）的嵌套时，会抛出携带字符索引的 `ApplicationException`，且保持目标对象不被修改。
- **向后兼容**：合法 JSON 的解析结果与 `parse(String)` 一致，原有的 `parse(String)` 与 `Struct` 接口保持不变，并完整覆盖 `JSONTestSuite` 的所有 `n_` 拒绝用例。注意 `parseStrict` 校验的是文本（`String`）而非原始字节——如需同时拒绝非法 UTF-8 字节序列，请在调用前自行按 UTF-8 解码请求体。
- **后续变更**：自 [1.8.5](whats-new-1.8.5.md) 起，`parseStrict` 在一次遍历中完成校验与构建，速度提升约五倍，结果保持不变。

```java
Builder body = new Builder();
body.parseStrict(request.body());          // 根元素必须为对象；默认最大深度 1000 层

Builders items = new Builders();
items.parseStrict(jsonArrayString, 32);    // 根元素必须为数组；最大深度 32 层（范围 1 到 1000）
```

---

### 升级到 1.8.3

在项目的 `pom.xml` 中更新依赖版本：

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.3</version>
</dependency>
```

随后运行 `bin/dispatcher update` 重新生成 `bin/dispatcher` / `bin/dispatcher.cmd`，或删除旧脚本后执行：

```bash
java -cp <tinystruct-1.8.3.jar路径> org.tinystruct.system.Dispatcher --version
```
