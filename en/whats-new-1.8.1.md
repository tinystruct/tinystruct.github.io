# What's New in tinystruct 1.8.1

This document highlights the changes introduced in tinystruct version 1.8.1, focusing on asynchronous actions (`@Action(isAsync = true)`), Java 21+ virtual threads (`server.virtual_threads`), clean URL routing across all server modules, dispatcher JDK 21 upgrade support, and security/dependency improvements.

For earlier changes, see [What's New in 1.8.0](whats-new-1.8.0.md) and [What's New in 1.7.40](whats-new-1.7.40.md).

---

## Highlights of 1.8.1

### 1. Asynchronous Actions (`@Action(isAsync = true)`)

- **`isAsync` attribute on `@Action`**: Mark blocking or long-running actions with `@Action(value = "...", isAsync = true)` so event-loop servers offload execution off I/O threads while keeping synchronous actions zero-overhead on the event loop.
- **Core propagation**: `org.tinystruct.application.Action` exposes `isAsync()` / `setAsync(boolean)` (preserved across `ActionRegistry` route copies), and `ApplicationManager` adds `isAsync(path, mode)` and `execute(action, path, context, mode)` so servers can inspect and execute pre-resolved actions without duplicate route matching.
- **Server module support**:
  - `tinystruct-netty-http-server` (`1.1.15`) offloads `isAsync = true` actions from Netty's event loop onto a dedicated async executor, preserving request context binding, template variable cleanup, and buffer lifecycle safety.
  - `tinystruct-tomcat-server` (`1.1.15`) dispatches `isAsync = true` actions via Servlet `AsyncContext` when virtual threads are disabled.

```java
@Action(value = "delay", description = "Wait asynchronously", isAsync = true)
public String delay(int ms, Response<?, ?> response) throws InterruptedException {
    if (ms > 0) {
        Thread.sleep(ms);
    }
    if (response != null) {
        response.addHeader(Header.CONTENT_TYPE.name(), "text/plain; charset=UTF-8");
    }
    return Integer.toString(ms);
}
```

### 2. Java 21+ Virtual Threads (`server.virtual_threads`)

- **Configuration**: Set `server.virtual_threads=true` in `application.properties` (default: `false`) or pass `--server-virtual-threads true` on the CLI across `HttpServer`, `NettyHttpServer` (`1.1.15`), `TomcatServer` (`1.1.15`), and `UndertowServer` (`1.1.6`).
- **Java 17 bytecode compatibility**: `ServerExecutorFactory` activates `Executors.newVirtualThreadPerTaskExecutor()` reflectively on Java 21+ and logs a warning while falling back cleanly to a bounded platform thread pool on Java 17–20.

```properties
server.virtual_threads=true
```

### 3. Clean URL Routing Across All Servers

- When `default.url_rewrite=enabled` is set, clean paths such as `/user/42` route identically to `/?q=user/42` across `HttpServer`, `NettyHttpServer`, `TomcatServer`, and `UndertowServer`.
- Server handlers preserve any `Content-Type` header already set by the action instead of overwriting it with `text/html`.

### 4. Dispatcher JDK 21 Upgrade Support

- `bin/dispatcher` and `bin/dispatcher.cmd` now check the resolved JDK major version at startup.
- On JDK < 21 in an interactive terminal, the launcher notifies that virtual threads require JDK 21+ and prompts to install a local OpenJDK 21 (Temurin LTS) in `jdk-21/` (default `N`).
- Users can upgrade later at any time with `bin/dispatcher --upgrade-jdk` (`bin\dispatcher.cmd --upgrade-jdk`), or suppress the check with `--skip-jdk-check` / `TINYSTRUCT_SKIP_JDK_CHECK=1`.
- Automatic JDK installation when no JDK is found now installs Temurin 21 LTS into `jdk-21/` (while remaining compatible with existing `jdk-17/` folders).

### 5. Security & Lighter Dependencies

- **Optional `lettuce-core`**: `io.lettuce:lettuce-core` is now marked `<optional>true</optional>` in `tinystruct`'s `pom.xml`, so downstream applications that do not use Redis no longer pull in Lettuce, Reactor, or Netty transitively. Applications using `RedisServer`, `RedisSession`, `RedisSessionRepository`, or `DistributedRedisLock` should declare `io.lettuce:lettuce-core` explicitly.
- **Netty 4.2.21.Final**: Upgraded `io.netty:netty-bom` to `4.2.21.Final` across core and `tinystruct-netty-http-server`.
- **JWT decompression hardening**: `JWTManager` disables built-in JWT decompression codecs (`DEF`/`GZIP`) before parsing signed claims to mitigate unbounded decompression attacks (`CVE-2026-142242`).

---

### Updating to 1.8.1

Update your `pom.xml` dependency version:

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.1</version>
</dependency>
```

Matching server module versions for 1.8.1:
- `tinystruct-netty-http-server`: `1.1.15`
- `tinystruct-tomcat-server`: `1.1.15`
- `tinystruct-undertow-server`: `1.1.6`
