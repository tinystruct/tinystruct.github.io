# What's New in tinystruct 1.8.4

This document highlights the changes introduced in tinystruct version 1.8.4, focusing on security hardening across the HTTP server, MCP, the dispatcher, outbound networking, mail, templates and the data layer, plus direct UTF-8 JSON output with `toByteBuffer()` and a single-pass JSON parser.

1.8.4 changes several defaults. Read [Behavior changes](#behavior-changes) before you upgrade.

For earlier changes, see [What's New in 1.8.3](whats-new-1.8.3.md) and [What's New in 1.8.2](whats-new-1.8.2.md).

---

## Behavior changes

### JSON

- **`Builder` and `Builders` are `final`**: subclasses, including anonymous `new Builder() { ... }` classes, no longer compile. The 1.8.3 rule that a nested subclass's own `toString()` is used during serialization no longer applies.
- **`null` elements in `Builders`** serialize as `null` instead of throwing `NullPointerException`.
- **Parser error messages**: some malformed input is still rejected, but with a different message. For example, `[{"a":1]` now reports `Expected quote at position N`.

### HTTP server

- **CORS** (built-in `HttpServer`):
  - When `cors.allowed.origins` is unset or empty, the server sends `Access-Control-Allow-Origin: *` instead of echoing the request `Origin`.
  - With `cors.allow.credentials=true`, you must list origins explicitly. If the list is empty or `*`, the server sends no CORS headers and logs a warning.
  - `Access-Control-Allow-Credentials` and `Vary: Origin` are sent only when the server echoes a listed origin.
  - Preflight no longer copies `Access-Control-Request-Method` and `Access-Control-Request-Headers` back to the client. Without configuration it allows `GET,POST,PUT,DELETE,OPTIONS,PATCH` and `Content-Type,Authorization,Mcp-Session-Id,Mcp-Conversation-Id`, with a max age of `3600`. Set `cors.allowed.headers` if clients send other headers, such as `X-Requested-With`.
- **Binary responses**: an action that returns `byte[]` or `ByteBuffer` without setting a type now gets `Content-Type: application/octet-stream`.
- **Session cap**: `MemorySessionRepository` holds at most `session.max.count` sessions (or `-Dtinystruct.session.max`, default `10000`). Past the cap it purges expired sessions first, then evicts the least recently used down to 90%. Each eviction fires `DESTROYED`, so under heavy load some users can lose their session.
- **SSE cap**: `SSEPushManager` accepts at most `sse.max.clients` clients (or `-Dtinystruct.sse.max.clients`, default `1000`). When it is full, `register(...)` returns `null` and the server answers `503` with `{"error":"Too many SSE clients"}`. A missing SSE endpoint returns `400`.
- **Cookies**: a cookie's default `maxAge` is now `-1`, which makes it a browser-session cookie. Before, a cookie without an explicit max age was sent as `Max-Age=0`, which deleted it. Call `setMaxAge(0)` when you want to delete a cookie.
- **Redirects (`Reforward`)**: the `from` parameter, the `Referer`, `setDefault(...)` and `match(...)` accept only relative paths that start with a single `/`, or `http`/`https` URLs for the request's own `Host`. Same-host URLs are reduced to a relative path. Every other target becomes `/`. The old http-to-https rewrite of the `Referer` is gone.
- **Uploads**: `Attachment.getFile()` writes to a temporary file named `tinystruct-upload-*<ext>` instead of the client-supplied name in the working directory. Use the new `saveTo(Path directory)` to store the file under its sanitized name. Multipart filenames are sanitized, and a part with an empty filename produces no attachment.

### MCP

- **SSE connections need the token**: `MCPApplication.handleSseConnect(...)` returns `401` when the `Authorization` header is missing or wrong. If `mcp.auth.token` is not configured, a random token is generated at startup, so clients that connected without a token in 1.8.3 now fail. Set `mcp.auth.token` and send it from your clients.
- **Source change**: `handleSseConnect(Request, Response)` now declares `throws ApplicationException`. Overrides and callers must handle it.
- **Logging**: the MCP `logging/setLevel` request changes only the `org.tinystruct.mcp` logger, not the JVM root logger.

### Dispatcher and system

- **Remote access (`--allow-remote-access`)**: the RMI registry does not start without a token (`--remote-token`, `dispatcher.remote.token` or `TINYSTRUCT_REMOTE_TOKEN`). It binds to `127.0.0.1` by default (`--remote-bind`, `dispatcher.remote.bind`). Only the `say` command is allowed unless you list others in `dispatcher.remote.allowed.commands`, and remote `install` must be listed there too. `RemoteDispatcher` is deprecated.
- **`generateKeyPair`** runs only from the CLI. It writes PEM files (`BEGIN PUBLIC KEY` / `BEGIN PRIVATE KEY`) instead of raw DER, ignores `--password`, and accepts only relative key paths inside `src/main/resources` (defaults `ca.pub` and `ca.pri`). Code that reads the old files must be updated.
- **`ApplicationManager.call(...)`** restores the thread's previous `Context` when the action finishes, even if it throws. Code that read `app.getContext()` after `call` returned now gets the previous context, or `null`.
- **Templates**: `<javascript>` blocks still run by default, but in a sandbox with no Java access (`Java.type`, `Packages` and similar fail). `self` is now a read-only view with only `getName()`, `getLocale()`, `getProperty(key)` and `toString()`. Set `template.javascript.enabled=false` to strip the blocks without running them.

### Outbound networking

- **URL protocols**: `URLHandlerFactory` accepts only `http` and `https` by default. To use `file:` or `ftp:` URLs, set `net.allowed.protocols=http,https,file,ftp`.
- **Response size limit**: `HTTPHandler` rejects response bodies larger than 50 MB (`http.max.response.bytes`, counted after gzip/deflate decoding). `FileHandler` and `FTPHandler` use `net.max.response.bytes` with the same 50 MB default. Streaming and SSE responses are not capped.
- **Form requests**: for `application/x-www-form-urlencoded` requests other than `GET`, `HEAD` and `DELETE`, parameters go only in the body and are no longer repeated in the query string.
- **OAuth2**: `OAuth2Client.identify(...)` sends the token request as a `POST` with a form body instead of a `GET`.

### Mail

- **Per-session properties**: `SMTPConnection` and `POP3Connection` no longer write into `System.getProperties()`, so JVM-wide `-Dmail.*` settings no longer reach these sessions.
- **TLS**: server identity checks (`mail.*.ssl.checkserveridentity`) are always on, so a certificate that does not match the host name, for example when you connect by IP, fails. With `mail.smtp.starttls.enable=true`, STARTTLS is required and there is no fallback to plaintext.
- **Header injection**: `SimpleMail` rejects CR, LF and NUL in the subject, sender and recipients, and parses addresses in strict mode.

### Data layer

- **SQL identifiers in repositories**: `append`, `appendAndGetId`, `update` and `delete` in every repository throw `IllegalArgumentException` before any JDBC call when a table name is not `table` or `schema.table`, or when a column name does not match `[A-Za-z_][A-Za-z0-9_$]*`. Names with spaces, hyphens or non-ASCII characters are rejected.
- **POJO generators**: the H2, SQL Server, MySQL and SQLite generators validate the class name and reject schema-qualified tables. The PostgreSQL generator still accepts `schema.table`.

---

## Highlights of 1.8.4

### 1. Direct UTF-8 JSON Output and a Single-Pass Parser

- **`Struct.toByteBuffer()`**: a new default method on `org.tinystruct.data.component.Struct` that returns the UTF-8 encoding of `toString()`. `Builder` and `Builders` override it with a writer that encodes straight to bytes, with no intermediate `String` or `StringBuilder`.
- **Same bytes as `toString()`**: the output is byte-for-byte equal to `toString().getBytes(UTF_8)`, including escaping and unpaired surrogates (written as `?`). The result is a writable heap buffer with position `0`.
- **`HttpServer` uses it**: when an action returns a `Builder` or `Builders`, the server writes `toByteBuffer()` directly. The action stays dual-mode: the CLI prints `toString()`. The response keeps the `text/html; charset=UTF-8` default type unless the action sets one.
- **Single-pass parsing**: `Builder.parse` and `Builders.parse` parse nested objects and arrays in one pass over the input. They no longer pre-scan for the matching bracket and copy a substring at every level, which cost quadratic time on deeply nested documents. The depth limit is still 1000.

```java
@Action("api/users")
public Builder users() {
    Builder response = new Builder();
    response.put("status", "success");
    response.put("data", loadUsers()); // Builders
    return response; // HTTP: written with toByteBuffer(); CLI: printed with toString()
}
```

### 2. HTTP Server Hardening

- **Header registry**: header names that clients send no longer add entries to the global `Header` registry, which stopped growing without bound. `Headers.contains(Header)` ignores case.
- **Sessions**: `findById` drops expired sessions, and `delete` fires `DESTROYED` only when a session was removed. New `maxSessions()` and `size()` methods.
- **SSE**: the SSE response headers are sent after the action runs, so an action that sets an error status gets that status as JSON and no stream is opened. Outside Netty, SSE uses a bounded thread pool. New `canRegister(sessionId)` and `getMaxClients()` methods.
- **JWT clock skew**: new `jwt.clock.skew.seconds` setting and `JWTManager.withClockSkew(Duration)` / `withClockSkewSeconds(long)` / `getClockSkewSeconds()`. `withTimezone(ZoneId)` no longer produces a negative skew for zones ahead of the server.
- **Headers sent once**: `ServerResponse` claims header sending atomically, so `sendRedirect` after a write no longer fails.

### 3. MCP Conversations and Authorization

- **Constant-time token checks**: `AuthorizationHandler.authenticate` compares tokens with `MessageDigest.isEqual` and returns `false` instead of throwing when no token is configured.
- **Per-conversation streams**: SSE streams are keyed by `sessionId#conversationId`. `MCPPushManager` adds `isValidConversationId(...)` (`[A-Za-z0-9._:-]{1,128}`), `streamKey(...)`, `push(sessionId, conversationId, message)`, `remove(sessionId, conversationId)` and `removeSession(sessionId)`. `MCPApplication` adds protected `getConversationId()` and `pushToConversation(Builder)`.
- **Invalid conversation ids**: an invalid `Mcp-Conversation-Id` gets `400` on SSE connect and a JSON-RPC `INVALID_REQUEST` error on disconnect.

### 4. Dispatcher

- **Guarded remote calls**: remote calls must carry the token, run in CLI mode and pass the command allow-list. Incoming RMI objects are checked by a deserialization filter.
- **`update`**: the version must look like `1.8.4` (an optional `-suffix` is allowed). `git pull` and `mvnw` run through `ProcessBuilder` instead of a shell, and a non-zero exit code fails the command.
- **`ClassFileLoader`**: class names are validated, paths that escape the base directory are refused, and `findClass` no longer changes the shared `default.apps.path` setting.

### 5. Outbound Networking

- **Opt-in SSRF protection**: set `http.ssrf.protection=true`, or call `HTTPHandler.setBlockPrivateNetworks(true)`, to block requests to loopback, private, link-local, multicast and other internal addresses. Redirects are then followed by hand, up to 5 hops, and every hop is checked. `Authorization` is dropped on cross-origin redirects.
- **`FileHandler` root**: set `net.file.base.dir` to confine `file:` reads to one directory, with symlinks resolved. Without it, `FileHandler` is unrestricted as before.
- **Encoding**: `FileHandler` and `FTPHandler` read UTF-8. `HTTPHandler` URL-encodes query keys, and a `null` value becomes `key=`.

### 6. Data, XML and Distributed Locks

- **Parameterized metadata query**: `PostgreSQLGenerator` binds its `information_schema` parameters and gains `find(String sql, Object[] parameters)`.
- **No external DTDs**: `DocumentEntityResolver` and `XHTMLEntityResolver` return an empty source for unknown entities and load mapped DTDs only from the classpath, never over `http`/`https`.
- **`DistributedRedisLock`**:
  - Each thread stores its own owner token, so one client can no longer release another client's lock. A thread that does not hold the lock can call `unlock()` safely; it does nothing.
  - The lock is reentrant per thread, and `tryLock(timeout, unit)` now waits for the full timeout.
  - The lease time is configurable with `redis.lock.ttl.ms` (default `30000`, previously a fixed 1 s).
  - The class implements `AutoCloseable`.
- **`DistributedLock`**: each lock id has a fair in-process gate, so waiters are served in order. Reentrancy stays per instance.
- **`DistributedHashMap`**: instances that share a data file now share a lock id, so they actually exclude each other. Reads see writes from other instances. The file has limits of 1,000,000 entries and 50 MB per entry, and corrupt files throw `IOException`. Keys are written as UTF-8.

### 7. Dependency Upgrades

- `sqlite-jdbc` 3.54.1.0 → 3.55.0.0
- `h2` 2.5.252 → 2.6.260
- `zxing` 3.5.4 → 3.6.0

---

### Updating to 1.8.4

Update your `pom.xml` dependency version:

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.4</version>
</dependency>
```

Then regenerate `bin/dispatcher` / `bin/dispatcher.cmd` with `bin/dispatcher update`, or remove them and run:

```bash
java -cp <path-to-tinystruct-1.8.4.jar> org.tinystruct.system.Dispatcher --version
```

Before you deploy, check the [Behavior changes](#behavior-changes), especially CORS with credentials, MCP clients that connect without a token, `file:`/`ftp:` URLs, uploads saved with `getFile()`, and subclasses of `Builder` or `Builders`.
