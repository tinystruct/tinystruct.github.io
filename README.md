# tinystruct framework Documentation

[English](en/) | [中文](zh/)

Welcome to the tinystruct framework documentation. This documentation provides comprehensive guidance for using and developing with the tinystruct framework.

欢迎查阅 tinystruct 框架文档。本文档为使用和开发 tinystruct 框架提供全面的指导。

## What's New in v1.8.5

- **Faster JSON Parsing**: `Builder` and `Builders` parse JSON about five times faster (13 KB average body: `parseStrict` 1,150 µs → 210 µs, `parse` 1,035 µs → 214 µs)
- **Number Parsing Without Exceptions**: one scan tells an integer from a fraction and parses it once, instead of catching a `NumberFormatException` for every `long` and fraction; value types are unchanged
- **Single-Pass `parseStrict`**: RFC 8259 checking and building happen in one iterative pass, so deep input cannot overflow the stack, and the target changes only when the whole text is accepted
- **No API or Behavior Changes**: results and error messages match 1.8.4
- **Detailed Release Notes**: See [What's New in 1.8.5](en/whats-new-1.8.5.md) ([中文版](zh/whats-new-1.8.5.md))

### Previous: v1.8.4 Highlights

- **Behavior Changes**: `Builder` and `Builders` are `final`; CORS sends `*` instead of echoing the `Origin` and requires an explicit origin list with credentials; MCP SSE connections need the `mcp.auth.token`; `URLHandlerFactory` allows only `http`/`https` by default; `Attachment.getFile()` writes to a temp file; remote dispatcher access requires a token. Read the release notes before upgrading
- **Direct UTF-8 JSON Output**: `Struct.toByteBuffer()` encodes `Builder`/`Builders` straight to UTF-8 bytes, `HttpServer` writes JSON results with it, and nested JSON is parsed in a single pass
- **HTTP Hardening**: capped sessions (`session.max.count`) and SSE clients (`sse.max.clients`), open-redirect protection in `Reforward`, sanitized upload filenames, a bounded header registry, and configurable JWT clock skew (`jwt.clock.skew.seconds`)
- **MCP, Dispatcher & Networking Hardening**: constant-time MCP token checks and per-conversation SSE streams, a token-guarded and loopback-bound remote dispatcher, opt-in SSRF protection (`http.ssrf.protection`) and 50 MB response caps for outbound requests, strict mail TLS, a sandboxed template JavaScript engine, and safer Redis and file-based locks
- **Detailed Release Notes**: See [What's New in 1.8.4](en/whats-new-1.8.4.md) ([中文版](zh/whats-new-1.8.4.md))

### Previous: v1.8.3 Highlights

- **`ByteBuffer` Response Writes**: Added `Response.writeAndFlush(ByteBuffer)` default method, zero-copy heap writes and 8 KB chunked direct-buffer writes in `ServerResponse`, and direct `ByteBuffer` return handling in `HttpServer`
- **Faster JSON Serialization (`Builder` & `Builders`)**: Serialize nested objects, lists, and arrays into a single shared `StringBuilder` while preserving subclass `toString()` overrides, append `Integer`/`Long` directly, and index `Object[]` without reflection
- **Fast-Path JSON String Escaping**: `StringUtilities.escape(String)` returns the original string with zero allocation when no characters need escaping
- **Strict RFC 8259 JSON Parsing (`parseStrict`)**: `Builder.parseStrict` and `Builders.parseStrict` validate untrusted JSON in a single iterative pass (`StrictStruct`) with configurable max nesting depth, leaving the target unchanged on error
- **Detailed Release Notes**: See [What's New in 1.8.3](en/whats-new-1.8.3.md) ([中文版](zh/whats-new-1.8.3.md))

### Previous: v1.8.2 Highlights

- **Faster Request Dispatch & Routing**: Pre-adapted `MethodHandle.invokeExact` handles and pre-classified parameters in `Action`, static and integer-suffix fast paths in `ActionRegistry`, and a fast path in `Mode.fromName`
- **Opt-In Shared Application Instance (`setSharedInstance(true)`)**: Stateless API applications can run matching-locale requests directly on a single registered instance instead of cloning per session (off by default), plus a bounded `Locale` cache in `AbstractApplication`
- **JSON & Core Runtime Improvements**: Valid JSON serialization for `Character` elements and nested arrays in `Builder`, lazy context IDs via `ApplicationContext.setIdSupplier(...)`, and `Settings.version()` tracking every in-memory change
- **Detailed Release Notes**: See [What's New in 1.8.2](en/whats-new-1.8.2.md) ([中文版](zh/whats-new-1.8.2.md))

### Previous: v1.8.1 Highlights

- **Asynchronous Actions (`@Action(isAsync = true)`)**: Offload blocking or long-running actions off Netty's event loop (`tinystruct-netty-http-server` 1.1.15) and onto Servlet `AsyncContext` (`tinystruct-tomcat-server` 1.1.15) while keeping sync actions zero-overhead
- **Java 21+ Virtual Threads (`server.virtual_threads`)**: Enable `server.virtual_threads=true` (or `--server-virtual-threads true`) across `HttpServer`, `NettyHttpServer`, `TomcatServer`, and `UndertowServer`, with automatic platform thread pool fallback on Java 17–20
- **Dispatcher JDK 21 Upgrade Support**: `bin/dispatcher` and `bin/dispatcher.cmd` check the JDK version, offer interactive local OpenJDK 21 upgrades, and provide `--upgrade-jdk` / `--skip-jdk-check`
- **Security & Lighter Dependencies**: `io.lettuce:lettuce-core` is now `<optional>true</optional>`, `netty-bom` upgraded to `4.2.21.Final`, and `JWTManager` disables built-in JWT decompression (`CVE-2026-142242`)
- **Detailed Release Notes**: See [What's New in 1.8.1](en/whats-new-1.8.1.md) ([中文版](zh/whats-new-1.8.1.md))

### Previous: v1.8.0 Highlights

- **Behavior Changes**: templates HTML-escape variables by default (use `HtmlVariable` for trusted markup), only server-issued session ids are accepted (`regenerateSession()` on login), request bodies over `default.http.max_content_length` get 413, malformed arguments get 400, `Settings.set()`/`remove()` no longer write to disk, and `bin/dispatcher` exits 1 when an action fails
- **SQL Injection Defense**: `SQLIdentifier` allow-lists table, column and `ORDER BY` identifiers at every boundary, with `SQLInjectionDetector` kept as defense in depth and parameterized SQL Server inserts
- **Reliable `sql-execute` Scripts**: stops at the first failing statement, prints rows for queries, and splits scripts with `SQLScriptSplitter` (comments, quoted identifiers, dollar quotes, `DELIMITER`)
- **Hardening & Bounded Resources**: XXE-safe `Document` parsing, Host header validation, LRU-bounded `Container`, bounded HTTP executor, SSE cleanup on disconnect and shutdown
- **Detailed Release Notes**: See [What's New in 1.8.0](en/whats-new-1.8.0.md) ([中文版](zh/whats-new-1.8.0.md))

### Previous: v1.7.40 Highlights

- **AI Coding-Agent Instructions & `bin/dispatcher agents`**: Automatically generates `AGENTS.md`, `CLAUDE.md`, and the bundled `tinystruct-patterns` skill (`.agents/skills/` and `.claude/skills/`) when missing in build-file projects; also available via `bin/dispatcher agents [--force]`
- **Default Auto-Incrementing `Application.version()`**: `AbstractApplication.version()` now defaults to build-time Git-history versioning via `ApplicationVersionGenerator` (`META-INF/tinystruct-versions.properties`)
- **MCP Execution & Schema Hardening**: Split `MCPTool.ToolMethod` into `bind()` and `invoke()` to prevent retrying overloads after runtime errors, enabled `-parameters` for name-based `@Argument` binding, and hardened `required`/`enum` schema validation for JSON-parsed schemas
- **API Modernization & Bug Fixes**: Replaced `JWTCodec` with `JWTSerializer`/`JWTDeserializer` (`AbstractSerializer`/`AbstractDeserializer`), updated `DistributedRedisLock` to `RedisURI.Builder.withAuthentication(...)`, and preserved original exception causes in `SQLiteGenerator` and `Watcher`
- **Detailed Release Notes**: See [What's New in 1.7.40](en/whats-new-1.7.40.md) ([中文版](zh/whats-new-1.7.40.md))

### Previous: v1.7.39 Highlights

- **TokenGuard Pre-Authentication Defense**: Added configurable `TokenGuard` defending against malformed, oversized, or malicious token inputs (length enforcement, whitespace/control char rejection, Base64 padding semantics, and compact JWT RFC 7515/7519 structure verification)
- **Catastrophic Backtracking Mitigation**: Configurable token block patterns with a bounded evaluation step budget (`50,000` steps) to prevent Regular Expression Denial of Service (ReDoS)
- **HTTP & MCP Security Status Mapping**: `HttpServer` and `AuthorizationHandler` integrate `TokenGuard`, returning `400 Bad Request` for malformed/oversized tokens, `401 Unauthorized` for failed auth, and `403 Forbidden` for policy-blocked tokens
- **Template Engine & ClassLoader Portability**: Standardized on cross-platform `'/'` template path separators in `AbstractApplication`, removed hardcoded `Locale.CHINA` comparison, added hierarchical ClassLoader resolution fallbacks, and prevented stream leaks with try-with-resources
- **DOM & Core Stability Fixes**: Fixed infinite loop in `Element.removeElement(String)`, preserved original `IOException` causes in `Document.load(...)`, and safely parsed URI user info in `ConnectionManager`
- **Detailed Release Notes**: See [What's New in 1.7.39](en/whats-new-1.7.39.md) ([中文版](zh/whats-new-1.7.39.md))

### Previous: v1.7.38 Highlights

- **Security & Dependency Upgrades**: Pinned `org.ow2.asm` (`9.11.1`) to resolve CVEs pulled transitively via `nashorn-core`, and upgraded `reactor-core` (`3.8.8`) and `sqlite-jdbc` (`3.54.1.0`)
- **JSON Round-Trip & Escaping Fixes**: Escaped object keys and quoted lookalike strings in `Builder`; preserved `Boolean`/`null` array literals and unescaped array strings in `Builders`
- **Faster Lock-File I/O & Configurable Timeouts**: Single-read `.lock` scanning in `Watcher` plus `distributed.lock.timeout` and `distributed.lock.file.timeout` settings (`5000` ms default)
- **Concurrency, Logging & App Lifecycle**: Eliminated `DistributedMessageQueue.take()` lock starvation, switched `LogFormatter` to thread-safe `DateTimeFormatter`, enabled `FileHandler` logging by default, cleaned up `ApplicationManager.uninstall()`, and undeprecated `Application.setAction(String, String)`
- **Ecosystem & Server Modules Updated**: `tinystruct-netty-http-server` (`1.1.12`), `tinystruct-tomcat-server` (`1.1.12`), `tinystruct-undertow-server` (`1.1.3`), `tinystruct-workflow` (`1.0.3`), and `tinystruct-typesafe` (`1.0.1`)
- **Detailed Release Notes**: See [What's New in 1.7.38](en/whats-new-1.7.38.md) ([中文版](zh/whats-new-1.7.38.md))

### Previous: v1.7.37 Highlights

- **Static File Serving Protection**: Strict static directory whitelisting (`server.static.dirs` / `server.static.dir`); project root files, configs, and sources cannot be downloaded
- **Path Traversal & Alias Mitigation**: Rejection of traversal sequences, null bytes, Windows NTFS alternate data streams (`::$DATA`), and trailing dot/space aliases
- **HTTP Caching & Conditional Requests**: Full support for `If-Modified-Since` (304 Not Modified), `Cache-Control`, and `Expires` headers
- **Server Modules Updated**: `tinystruct-netty-http-server` (1.1.11), `tinystruct-tomcat-server` (1.1.11), and `tinystruct-undertow-server` (1.1.2)
- **Detailed Release Notes**: See [What's New in 1.7.37](en/whats-new-1.7.37.md) ([中文版](zh/whats-new-1.7.37.md))

### Previous: v1.7.36 Highlights

- **Configurable Logging Handlers**: `handlers` property with `FileHandler` support (rotation, size limit)
- **Hardened MCP Server**: Initialization enforced, active sessions kept alive, auth token no longer logged
- **Kafka Client Removed**: `KafkaClient` and Kafka dependencies dropped from the framework
- **Detailed Release Notes**: See [What's New in 1.7.36](en/whats-new-1.7.36.md) ([中文版](zh/whats-new-1.7.36.md))

### Previous: v1.7.35 Highlights

- **Dependency Upgrades**: Lettuce 7.8.0, H2 2.5.252, Mockito 5.24.0, and Netty BOM 4.2.18.Final
- **CVE Patches**: Patched versions of vulnerable transitive dependencies (Netty, zstd-jni, lz4-java, snappy-java, Reactor)
- **Reliable Interrupt Handling**: `DistributedMessageQueue` and `AlarmClock` now restore the thread interrupt flag
- **Detailed Release Notes**: See [What's New in 1.7.35](en/whats-new-1.7.35.md) ([中文版](zh/whats-new-1.7.35.md))

### Previous: v1.7.34 Highlights

- **Annotation-Driven ORM**: `@Table`, `@Id` and `@Column` for code-first POJO mapping, with opt-in table auto-creation
- **Enum-Collection Arguments**: `@Action` methods accept `List<EnumType>` from comma-separated input

### Previous: v1.7.30 Highlights

- **PostgreSQL Database Support**: `Type.PostgreSQL` and `PostgreSQLServer`, including a dedicated POJO generator

### Previous: v1.7.29 Highlights

- **Asymmetric RSA & Configurable JWT Security**: RSA public/private key pairs and flexible configuration via `application.properties`
- **Advanced HTTP Server Security**: Host header filtering (`server.name`), path traversal prevention, and secure cookies
- **Decoupled Architecture**: Domain-independent `HttpServer` and `SSEPushManager` for seamless multi-domain deployments
- **Enhanced MCP & AI Support**: Overloaded tool methods, schema merging, idle session watchdogs, and auto-cleanup
- **ANSI Console Logging**: Modern color-coded console logs with Java 9+ `StackWalker` caller tracing
- **Configurable HTTP Timeouts**: Custom connect and read timeouts on `URLRequest` and `HTTPHandler`
- **High Performance**: Handling over 86,000 requests per second with ultra-low latency (~17ms)
- **Full Release Notes**: [What's New in 1.7.29](en/whats-new-1.7.29.md) ([中文版](zh/whats-new-1.7.29.md))

## Choose Your Language / 选择语言

### [English Documentation](en/)
- [Getting Started](en/getting-started.md)
- [Core Concepts](en/core-concepts.md)
- [Web Applications](en/web-applications.md)
- [CLI Applications](en/cli-applications.md)
- [Configuration](en/configuration.md)
- [Database Integration](en/database.md)
- [Advanced Features](en/advanced-features.md)
- [Best Practices](en/best-practices.md)
- [What's New in 1.8.5](en/whats-new-1.8.5.md)
- [What's New in 1.8.4](en/whats-new-1.8.4.md)
- [What's New in 1.8.3](en/whats-new-1.8.3.md)
- [What's New in 1.8.2](en/whats-new-1.8.2.md)
- [What's New in 1.8.1](en/whats-new-1.8.1.md)
- [What's New in 1.8.0](en/whats-new-1.8.0.md)
- [What's New in 1.7.40](en/whats-new-1.7.40.md)
- [What's New in 1.7.39](en/whats-new-1.7.39.md)
- [What's New in 1.7.38](en/whats-new-1.7.38.md)
- [What's New in 1.7.37](en/whats-new-1.7.37.md)
- [What's New in 1.7.36](en/whats-new-1.7.36.md)
- [What's New in 1.7.35](en/whats-new-1.7.35.md)
- [What's New in 1.7.30](en/whats-new-1.7.30.md)
- [What's New in 1.7.29](en/whats-new-1.7.29.md)
- API Reference
  - [Application API](en/api/application.md)
  - [Action API](en/api/action.md)
  - [Configuration API](en/api/configuration.md)
  - [Database API](en/api/database.md)

### [中文文档](zh/)
- [入门指南](zh/getting-started.md)
- [核心概念](zh/core-concepts.md)
- [Web应用开发](zh/web-applications.md)
- [命令行应用](zh/cli-applications.md)
- [配置说明](zh/configuration.md)
- [数据库集成](zh/database.md)
- [高级特性](zh/advanced-features.md)
- [最佳实践](zh/best-practices.md)
- [1.8.5 新特性](zh/whats-new-1.8.5.md)
- [1.8.4 新特性](zh/whats-new-1.8.4.md)
- [1.8.3 新特性](zh/whats-new-1.8.3.md)
- [1.8.2 新特性](zh/whats-new-1.8.2.md)
- [1.8.1 新特性](zh/whats-new-1.8.1.md)
- [1.8.0 新特性](zh/whats-new-1.8.0.md)
- [1.7.40 新特性](zh/whats-new-1.7.40.md)
- [1.7.39 新特性](zh/whats-new-1.7.39.md)
- [1.7.38 新特性](zh/whats-new-1.7.38.md)
- [1.7.37 新特性](zh/whats-new-1.7.37.md)
- [1.7.36 新特性](zh/whats-new-1.7.36.md)
- [1.7.35 新特性](zh/whats-new-1.7.35.md)
- [1.7.30 新特性](zh/whats-new-1.7.30.md)
- [1.7.29 新特性](zh/whats-new-1.7.29.md)
- API参考
  - [应用程序 API](zh/api/application.md)
  - [动作 API](zh/api/action.md)
  - [配置 API](zh/api/configuration.md)
  - [数据库 API](zh/api/database.md)

## Quick Start

### Using the tinystruct Archetype

The fastest way to get started is using the tinystruct archetype:

```bash
# Follow the archetype to create a project quickly
https://github.com/tinystruct/tinystruct-archetype
```

### Manual Installation

Add the dependency to your `pom.xml`:

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.5</version>
    <classifier>jar-with-dependencies</classifier>
</dependency>
```

### Basic Example

```java
package tinystruct.examples;

import org.tinystruct.AbstractApplication;
import org.tinystruct.ApplicationException;
import org.tinystruct.system.annotation.Action;
import org.tinystruct.system.annotation.Action.Mode;

public class Example extends AbstractApplication {

    @Override
    public void init() {
        // Initialization code
    }

    @Override
    public String version() {
        return "1.0";
    }

    @Action("praise")
    public String praise() {
        return "Praise the Lord!";
    }

    @Action("say")
    public String say(String words) {
        return words;
    }

    // HTTP method-specific actions
    @Action(value = "hello", mode = Mode.HTTP_GET)
    public String helloGet() {
        return "GET";
    }

    @Action(value = "hello", mode = Mode.HTTP_POST)
    public String helloPost() {
        return "POST";
    }
}
```

## Why Choose tinystruct?

### Modern Design Philosophy

1. **No `main()` method required** - Applications start directly with CLI commands
2. **Unified CLI and Web** - Write once, run anywhere (CLI or Web)
3. **Built-in lightweight HTTP servers** - Netty, Tomcat, or Undertow
4. **Minimal configuration** - No excessive XML or YAML
5. **Performance-first architecture** - Zero overhead, no reflection-based scanning
6. **AI-ready** - Designed for AI integration with MCP support

### Performance Benchmarks

tinystruct is listed on [HTTP Arena](https://http-arena.com/frameworks/tinystruct/), an open benchmark that runs every framework on the same machine: an AMD Ryzen Threadripper PRO 3995WX (64 cores, 128 threads) with 251 GiB of RAM on Ubuntu 24.04. The entry runs tinystruct 1.8.5 on `tinystruct-netty-http-server` 1.1.21 (Netty 4.2.22, Temurin 27 JRE), and its source is in the [HttpArena repository](https://github.com/http-arena/HttpArena/tree/main/frameworks/tinystruct).

Rankings in the results of 2026-12-26:

- **HTTP/1.1 composite**: 12th of 93 frameworks, and 3rd of 9 Java entries (bronze)
- **HTTP/2 composite**: 16th of 35 frameworks, and 2nd of 7 Java entries (silver)

| Profile | What it measures | Connections | Requests/sec | Avg latency | p99 latency |
|---------|------------------|------------:|-------------:|------------:|------------:|
| Baseline | Keep-alive GET, one request at a time per connection | 4,096 | 2,377,437 | 1.72 ms | 3.36 ms |
| Short-lived | Baseline with each connection closed after 10 requests | 4,096 | 1,812,382 | 2.24 ms | 42.40 ms |
| Async Delay | Requests each waiting on a timer named in the path | 32,000 | 2,305,556 | 13.88 ms | 23.30 ms |
| CON-1M | One million held keep-alive connections, one request each every 4 s | 1,000,000 | 249,964 | 0.059 ms | 0.097 ms |
| Latency-1M | Offered load fixed at 1,000,000 requests/sec | 1,024 | 997,671 | 0.119 ms | 0.211 ms |
| JSON TLS | JSON serialization over HTTP/1.1 with TLS | 4,096 | 846,345 | 4.87 ms | 11.51 ms |
| JSON Comp | JSON serialization with gzip or Brotli | 4,096 | 375,078 | 8.70 ms | 30.70 ms |
| JSON | Parse a 2–24 KiB JSON body, reorder its arrays, write it back | 4,096 | 145,913 | 25.84 ms | 442.7 ms |
| Static TLS | Twenty static files of mixed type and size over TLS | 1,024 | 382,316 | 2.69 ms | 6.42 ms |
| HTTP/2 Baseline | Baseline over HTTP/2 with TLS | 256 | 3,030,992 | 8.14 ms | 17.30 ms |
| HTTP/2 Baseline (h2c) | Baseline over cleartext HTTP/2 | 256 | 3,104,323 | 8.02 ms | 17.15 ms |
| HTTP/2 JSON (h2c) | JSON serialization over cleartext HTTP/2 | 1,024 | 1,004,015 | 31.76 ms | 66.77 ms |

Requests/sec is the best of three runs, and the latency figures come from that run. See the [tinystruct page on HTTP Arena](https://http-arena.com/frameworks/tinystruct/) for every profile, with CPU and memory use, and for comparisons with other frameworks.

Compared with the previous results (tinystruct 1.8.3, 2026-12-18), the JSON profile went from 26,916 to 145,913 requests/sec, and its p99 latency from 2,940 ms to 442.7 ms. It is the only profile that parses a JSON request body; the other JSON profiles serialize a dataset loaded at startup. The gain comes from the parser changes in 1.8.4 and 1.8.5 ([What's New in 1.8.5](en/whats-new-1.8.5.md)), and from returning `Builder`/`Struct` results that the Netty module writes with `toByteBuffer()`, added in [1.8.4](en/whats-new-1.8.4.md) ([HttpArena PR #2149](https://github.com/http-arena/HttpArena/pull/2149)). JSON TLS rose from 746,393 to 846,345 requests/sec and HTTP/2 JSON (h2c) from 891,073 to 1,004,015.

## Architecture

tinystruct follows a modular, action-oriented architecture that enables:

- Code reuse between CLI and web applications
- Unified interface through `@Action` annotation
- Plugin-based extensibility
- Low-latency direct method invocation
- Flexible deployment options (monolithic, microservices, or hybrid)

![Architecture](architecture.gif)

## Support / 赞助

If tinystruct is useful to you, please consider supporting the project: [opencollective.com/tinystruct](https://opencollective.com/tinystruct)
如果 tinystruct 对您有帮助，欢迎通过 [Open Collective](https://opencollective.com/tinystruct) 赞助本项目。

## Contributing / 贡献

If you'd like to contribute to this documentation, please:
如果您想为此文档做出贡献,请：

1. Fork the repository / 复刻仓库
2. Create a new branch for your changes / 创建新的分支
3. Submit a pull request with your improvements / 提交拉取请求

## License / 许可证

This documentation is licensed under the same terms as the tinystruct framework (Apache License 2.0).
本文档采用与 tinystruct 框架相同的许可条款。
