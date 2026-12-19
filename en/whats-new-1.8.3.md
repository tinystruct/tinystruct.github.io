# What's New in tinystruct 1.8.3

This document highlights the changes introduced in tinystruct version 1.8.3, focusing on `ByteBuffer` response writes for zero-copy HTTP output, faster JSON serialization in `Builder` and `Builders`, and fast-path JSON string escaping in `StringUtilities`.

For earlier changes, see [What's New in 1.8.2](whats-new-1.8.2.md) and [What's New in 1.8.1](whats-new-1.8.1.md).

---

## Highlights of 1.8.3

### 1. `ByteBuffer` Response Writes (`Response`, `ServerResponse`, `HttpServer`)

- **New `Response.writeAndFlush(ByteBuffer)` method**: Added a default `writeAndFlush(ByteBuffer buffer)` method on `org.tinystruct.http.Response` that advances the buffer's position to its limit. NIO- and Netty-backed response implementations can override it to avoid intermediate `byte[]` copies, while custom `Response` implementations automatically fall back to `writeAndFlush(byte[])` (and handle `null` or empty buffers cleanly).
- **Zero-copy heap & chunked direct writes in `ServerResponse`**: `org.tinystruct.http.ServerResponse` overrides `writeAndFlush(ByteBuffer)` to write heap-backed buffers (`buffer.hasArray()`) straight from their backing array without copying, and streams direct or read-only buffers in bounded 8 KB (`8192`-byte) chunks.
- **Direct `ByteBuffer` returns in `HttpServer`**: Both `handleRequest` and `handleDefaultPage` in `org.tinystruct.system.HttpServer` now recognize `ByteBuffer` (as well as `byte[]` on the default page) returned from an `@Action` method and flush it directly via `response.writeAndFlush(...)`, without converting through `String` or forcing a `text/html` `Content-Type`.

```java
@Action("binary")
public ByteBuffer binary() {
    getContext().getAttribute("HTTP_RESPONSE"); // set Content-Type if needed
    return ByteBuffer.wrap(payloadBytes);
}
```

### 2. Faster JSON Serialization (`Builder` & `Builders`)

- **Single shared `StringBuilder` for nested structures**: `Builder` and `Builders` now serialize nested `Builder` objects, `Builders` lists, and nested arrays straight into a single shared `StringBuilder` via package-private `append(StringBuilder)` instead of allocating intermediate `String` objects at every nesting level.
- **Preserves subclass `toString()` overrides**: Exact class checks (`value.getClass() == Builder.class` / `Builders.class`) ensure subclasses with custom `toString()` implementations still take the `toString()` path.
- **Lower allocation & reflection overhead**: `Integer` and `Long` values are appended directly via `StringBuilder.append(int)` / `append(long)` without temporary `String` allocations, `Object[]` arrays are indexed directly without `java.lang.reflect.Array` reflection overhead (primitive arrays continue to use `Array.get`), and single-value `Builder.toString()` returns its formatted text directly without allocating a buffer.

### 3. Fast-Path JSON String Escaping (`StringUtilities.escape`)

- **Zero-allocation pass-through**: `org.tinystruct.system.util.StringUtilities.escape(String)` now scans for the first character requiring escaping (`c < 0x20`, `"`, or `\`) and returns the input `String` unchanged when none is found—eliminating allocations for ordinary JSON keys and string values.
- **Efficient prefix copy**: When escaping is required, the clean prefix is copied in one call (`buffer.append(raw, 0, first)`) into a right-sized `StringBuilder(len + 16)`.

---

### Updating to 1.8.3

Update your `pom.xml` dependency version:

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.3</version>
</dependency>
```

Then regenerate `bin/dispatcher` / `bin/dispatcher.cmd` with `bin/dispatcher update`, or remove them and run:

```bash
java -cp <path-to-tinystruct-1.8.3.jar> org.tinystruct.system.Dispatcher --version
```
