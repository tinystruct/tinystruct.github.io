# tinystruct 1.8.4 新特性

本文档介绍 tinystruct 1.8.4 版本的变更，聚焦于 HTTP 服务器、MCP、Dispatcher、出站网络、邮件、模板与数据层的安全加固，以及通过 `toByteBuffer()` 直接输出 UTF-8 JSON 和单遍 JSON 解析。

1.8.4 调整了若干默认行为，升级前请先阅读[行为变更](#行为变更)。

历史版本变更请参阅 [1.8.3 新特性](whats-new-1.8.3.md) 与 [1.8.2 新特性](whats-new-1.8.2.md)。

---

## 行为变更

### JSON

- **`Builder` 与 `Builders` 改为 `final`**：子类（包括匿名类 `new Builder() { ... }`）将无法编译。1.8.3 中“序列化嵌套子类时使用其自身 `toString()`”的规则不再适用。
- **`Builders` 中的 `null` 元素**会序列化为 `null`，不再抛出 `NullPointerException`。
- **解析错误信息**：部分畸形输入仍会被拒绝，但错误信息有所不同。例如 `[{"a":1]` 现在报告 `Expected quote at position N`。

### HTTP 服务器

- **CORS**（内置 `HttpServer`）：
  - `cors.allowed.origins` 未设置或为空时，服务器返回 `Access-Control-Allow-Origin: *`，不再回显请求的 `Origin`。
  - 启用 `cors.allow.credentials=true` 时必须显式列出允许的来源。如果列表为空或为 `*`，服务器不发送任何 CORS 头，并记录一条警告。
  - 只有在回显列表中的来源时，才发送 `Access-Control-Allow-Credentials` 与 `Vary: Origin`。
  - 预检请求不再把 `Access-Control-Request-Method` 与 `Access-Control-Request-Headers` 原样返回。未配置时允许 `GET,POST,PUT,DELETE,OPTIONS,PATCH` 与 `Content-Type,Authorization,Mcp-Session-Id,Mcp-Conversation-Id`，缓存时间为 `3600`。如果客户端发送其他请求头（例如 `X-Requested-With`），请设置 `cors.allowed.headers`。
- **二进制响应**：Action 返回 `byte[]` 或 `ByteBuffer` 且未设置类型时，响应默认使用 `Content-Type: application/octet-stream`。
- **会话上限**：`MemorySessionRepository` 最多保存 `session.max.count` 个会话（或 `-Dtinystruct.session.max`，默认 `10000`）。超出上限时先清理过期会话，再按最近最少使用淘汰到上限的 90%。每次淘汰都会触发 `DESTROYED`，因此在高负载下部分用户可能丢失会话。
- **SSE 上限**：`SSEPushManager` 最多接受 `sse.max.clients` 个客户端（或 `-Dtinystruct.sse.max.clients`，默认 `1000`）。已满时 `register(...)` 返回 `null`，服务器返回 `503` 与 `{"error":"Too many SSE clients"}`。缺少 SSE 端点时返回 `400`。
- **Cookie**：Cookie 的默认 `maxAge` 改为 `-1`，即浏览器会话 Cookie。此前未显式设置有效期的 Cookie 会以 `Max-Age=0` 发送，导致被浏览器删除。如需删除 Cookie，请调用 `setMaxAge(0)`。
- **重定向（`Reforward`）**：`from` 参数、`Referer`、`setDefault(...)` 与 `match(...)` 只接受以单个 `/` 开头的相对路径，或指向当前请求 `Host` 的 `http`/`https` URL。同主机 URL 会被转换为相对路径，其他目标一律变为 `/`。原先把 `Referer` 从 http 改写为 https 的逻辑已移除。
- **文件上传**：`Attachment.getFile()` 写入名为 `tinystruct-upload-*<扩展名>` 的临时文件，不再使用客户端提供的文件名写入工作目录。如需以清理后的文件名保存，请使用新方法 `saveTo(Path directory)`。multipart 文件名会被清理，文件名为空的部分不会生成附件。

### MCP

- **SSE 连接需要令牌**：`Authorization` 头缺失或错误时，`MCPApplication.handleSseConnect(...)` 返回 `401`。未配置 `mcp.auth.token` 时启动会生成随机令牌，因此 1.8.3 中不带令牌连接的客户端将会失败。请设置 `mcp.auth.token` 并在客户端中发送。
- **源码不兼容**：`handleSseConnect(Request, Response)` 现在声明 `throws ApplicationException`，覆盖或调用该方法的代码需要处理此异常。
- **日志**：MCP 的 `logging/setLevel` 请求只修改 `org.tinystruct.mcp` 日志器，不再修改 JVM 根日志器。

### Dispatcher 与系统

- **远程访问（`--allow-remote-access`）**：没有令牌（`--remote-token`、`dispatcher.remote.token` 或 `TINYSTRUCT_REMOTE_TOKEN`）时不会启动 RMI 注册表。默认绑定 `127.0.0.1`（`--remote-bind`、`dispatcher.remote.bind`）。除非在 `dispatcher.remote.allowed.commands` 中列出其他命令，否则只允许 `say`；远程 `install` 也必须列在其中。`RemoteDispatcher` 已标记为弃用。
- **`generateKeyPair`** 仅能从 CLI 运行。它输出 PEM 文件（`BEGIN PUBLIC KEY` / `BEGIN PRIVATE KEY`）而不是原始 DER，忽略 `--password`，并且只接受 `src/main/resources` 内的相对路径（默认 `ca.pub` 与 `ca.pri`）。读取旧格式文件的代码需要更新。
- **`ApplicationManager.call(...)`** 在 Action 结束后（包括抛出异常时）恢复线程之前的 `Context`。在 `call` 返回后读取 `app.getContext()` 的代码，现在得到的是之前的上下文或 `null`。
- **模板**：`<javascript>` 块默认仍会执行，但运行在禁止访问 Java 的沙箱中（`Java.type`、`Packages` 等会失败）。`self` 变为只读视图，只提供 `getName()`、`getLocale()`、`getProperty(key)` 与 `toString()`。设置 `template.javascript.enabled=false` 可直接移除这些块而不执行。

### 出站网络

- **URL 协议**：`URLHandlerFactory` 默认只接受 `http` 与 `https`。如需使用 `file:` 或 `ftp:` URL，请设置 `net.allowed.protocols=http,https,file,ftp`。
- **响应大小上限**：`HTTPHandler` 拒绝超过 50 MB 的响应体（`http.max.response.bytes`，按 gzip/deflate 解压后的大小计算）。`FileHandler` 与 `FTPHandler` 使用 `net.max.response.bytes`，默认同样为 50 MB。流式与 SSE 响应不受此限制。
- **表单请求**：对于 `GET`、`HEAD`、`DELETE` 以外的 `application/x-www-form-urlencoded` 请求，参数只放在请求体中，不再同时附加到查询字符串。
- **OAuth2**：`OAuth2Client.identify(...)` 以带表单请求体的 `POST` 发送令牌请求，不再使用 `GET`。

### 邮件

- **按会话的属性**：`SMTPConnection` 与 `POP3Connection` 不再写入 `System.getProperties()`，因此 JVM 级别的 `-Dmail.*` 设置不再作用于这些会话。
- **TLS**：服务器身份校验（`mail.*.ssl.checkserveridentity`）始终开启，证书与主机名不匹配（例如通过 IP 连接）时将会失败。设置 `mail.smtp.starttls.enable=true` 时 STARTTLS 为必需，不再回退到明文。
- **头注入**：`SimpleMail` 拒绝主题、发件人与收件人中的 CR、LF 与 NUL，并以严格模式解析地址。

### 数据层

- **仓库中的 SQL 标识符**：所有仓库的 `append`、`appendAndGetId`、`update` 与 `delete` 在执行 JDBC 调用前进行校验。表名不是 `table` 或 `schema.table`，或列名不匹配 `[A-Za-z_][A-Za-z0-9_$]*` 时，抛出 `IllegalArgumentException`。包含空格、连字符或非 ASCII 字符的名称会被拒绝。
- **POJO 生成器**：H2、SQL Server、MySQL 与 SQLite 生成器会校验类名，并拒绝带 schema 前缀的表名。PostgreSQL 生成器仍接受 `schema.table`。

---

## 1.8.4 亮点

### 1. 直接输出 UTF-8 JSON 与单遍解析

- **`Struct.toByteBuffer()`**：`org.tinystruct.data.component.Struct` 新增默认方法，返回 `toString()` 的 UTF-8 编码。`Builder` 与 `Builders` 覆盖了该方法，直接编码为字节，不创建中间 `String` 或 `StringBuilder`。
- **与 `toString()` 字节一致**：输出与 `toString().getBytes(UTF_8)` 逐字节相同，包括转义规则和未配对代理字符（写为 `?`）。返回值是可写的堆缓冲区，position 为 `0`。
- **`HttpServer` 直接使用**：Action 返回 `Builder` 或 `Builders` 时，服务器直接写出 `toByteBuffer()`。Action 依然是双模式的：CLI 打印 `toString()`。除非 Action 自行设置，响应类型默认仍为 `text/html; charset=UTF-8`。
- **单遍解析**：`Builder.parse` 与 `Builders.parse` 一次遍历即可解析嵌套的对象和数组，不再在每一层预先查找匹配的括号并复制子串。旧做法在深度嵌套的文档上需要平方级时间。深度上限仍为 1000。

```java
@Action("api/users")
public Builder users() {
    Builder response = new Builder();
    response.put("status", "success");
    response.put("data", loadUsers()); // Builders
    return response; // HTTP：以 toByteBuffer() 写出；CLI：以 toString() 打印
}
```

### 2. HTTP 服务器加固

- **请求头注册表**：客户端发送的请求头名称不再加入全局 `Header` 注册表，注册表不会再无限增长。`Headers.contains(Header)` 忽略大小写。
- **会话**：`findById` 会移除过期会话，`delete` 只在确实删除了会话时触发 `DESTROYED`。新增 `maxSessions()` 与 `size()` 方法。
- **SSE**：SSE 响应头在 Action 执行后才发送，因此设置了错误状态的 Action 会以 JSON 返回该状态，不会打开事件流。非 Netty 环境下 SSE 使用有界线程池。新增 `canRegister(sessionId)` 与 `getMaxClients()` 方法。
- **JWT 时钟偏差**：新增 `jwt.clock.skew.seconds` 配置，以及 `JWTManager.withClockSkew(Duration)` / `withClockSkewSeconds(long)` / `getClockSkewSeconds()`。对于领先于服务器时区的时区，`withTimezone(ZoneId)` 不再产生负的偏差值。
- **响应头只发送一次**：`ServerResponse` 以原子方式占用响应头发送权，写出后再调用 `sendRedirect` 不再失败。

### 3. MCP 会话与鉴权

- **恒定时间令牌比较**：`AuthorizationHandler.authenticate` 使用 `MessageDigest.isEqual` 比较令牌；未配置令牌时返回 `false` 而不是抛出异常。
- **按对话划分的事件流**：SSE 流以 `sessionId#conversationId` 为键。`MCPPushManager` 新增 `isValidConversationId(...)`（`[A-Za-z0-9._:-]{1,128}`）、`streamKey(...)`、`push(sessionId, conversationId, message)`、`remove(sessionId, conversationId)` 与 `removeSession(sessionId)`。`MCPApplication` 新增受保护方法 `getConversationId()` 与 `pushToConversation(Builder)`。
- **无效的对话 ID**：SSE 连接时 `Mcp-Conversation-Id` 无效返回 `400`，断开连接时返回 JSON-RPC `INVALID_REQUEST` 错误。

### 4. Dispatcher

- **受保护的远程调用**：远程调用必须携带令牌、以 CLI 模式运行并通过命令白名单。传入的 RMI 对象会经过反序列化过滤器检查。
- **`update`**：版本号必须形如 `1.8.4`（允许可选的 `-后缀`）。`git pull` 与 `mvnw` 通过 `ProcessBuilder` 执行而非 shell，退出码非零时命令失败。
- **`ClassFileLoader`**：校验类名，拒绝逃逸出基础目录的路径，`findClass` 不再修改共享的 `default.apps.path` 配置。

### 5. 出站网络

- **可选的 SSRF 防护**：设置 `http.ssrf.protection=true`，或调用 `HTTPHandler.setBlockPrivateNetworks(true)`，即可阻止对回环、私有、链路本地、组播等内部地址的请求。启用后重定向改为手动跟随，最多 5 跳，每一跳都会检查；跨源重定向时丢弃 `Authorization`。
- **`FileHandler` 根目录**：设置 `net.file.base.dir` 可将 `file:` 读取限制在一个目录内（会解析符号链接）。未设置时，`FileHandler` 与以往一样不受限制。
- **编码**：`FileHandler` 与 `FTPHandler` 以 UTF-8 读取。`HTTPHandler` 会对查询参数名进行 URL 编码，`null` 值写为 `key=`。

### 6. 数据、XML 与分布式锁

- **参数化元数据查询**：`PostgreSQLGenerator` 对 `information_schema` 查询绑定参数，并新增 `find(String sql, Object[] parameters)`。
- **不再加载外部 DTD**：`DocumentEntityResolver` 与 `XHTMLEntityResolver` 对未知实体返回空的输入源，映射的 DTD 只从类路径加载，不再通过 `http`/`https` 获取。
- **`DistributedRedisLock`**：
  - 每个线程保存自己的持有者令牌，一个客户端不能再释放另一个客户端的锁。未持有锁的线程调用 `unlock()` 是安全的，不会产生任何效果。
  - 锁按线程可重入，`tryLock(timeout, unit)` 会等待完整的超时时间。
  - 租约时间可通过 `redis.lock.ttl.ms` 配置（默认 `30000`，此前固定为 1 秒）。
  - 该类实现了 `AutoCloseable`。
- **`DistributedLock`**：每个锁 ID 拥有一个公平的进程内闸门，等待者按顺序获得锁。可重入性仍按实例计算。
- **`DistributedHashMap`**：共享同一数据文件的实例现在共享同一个锁 ID，真正实现互斥。读取能看到其他实例的写入。数据文件限制为最多 1,000,000 条记录、每条 50 MB，损坏的文件会抛出 `IOException`。键以 UTF-8 写入。

### 7. 依赖升级

- `sqlite-jdbc` 3.54.1.0 → 3.55.0.0
- `h2` 2.5.252 → 2.6.260
- `zxing` 3.5.4 → 3.6.0

---

### 升级到 1.8.4

在项目的 `pom.xml` 中更新依赖版本：

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.4</version>
</dependency>
```

随后运行 `bin/dispatcher update` 重新生成 `bin/dispatcher` / `bin/dispatcher.cmd`，或删除旧脚本后执行：

```bash
java -cp <tinystruct-1.8.4.jar路径> org.tinystruct.system.Dispatcher --version
```

部署前请检查[行为变更](#行为变更)，特别是带凭据的 CORS、不带令牌连接的 MCP 客户端、`file:`/`ftp:` URL、通过 `getFile()` 保存的上传文件，以及 `Builder` 或 `Builders` 的子类。
