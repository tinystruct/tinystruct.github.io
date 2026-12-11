# tinystruct 1.8.1 新特性

本文档介绍 tinystruct 1.8.1 版本的变更，聚焦于异步 Action（`@Action(isAsync = true)`）、Java 21+ 虚拟线程（`server.virtual_threads`）、全服务器模块的无参数路径路由、Dispatcher 的 JDK 21 升级引导以及安全与依赖瘦身。

历史版本变更请参阅 [1.8.0 新特性](whats-new-1.8.0.md) 与 [1.7.40 新特性](whats-new-1.7.40.md)。

---

## 1.8.1 亮点

### 1. 异步 Action（`@Action(isAsync = true)`）

- **`@Action` 新增 `isAsync` 属性**：将阻塞或耗时操作标记为 `@Action(value = "...", isAsync = true)`，事件循环服务器会自动将其卸载到异步执行器，而同步 Action 继续零开销运行在事件循环线程上。
- **核心层传递**：`org.tinystruct.application.Action` 新增 `isAsync()` / `setAsync(boolean)`（在 `ActionRegistry` 路由复制时自动保留）；`ApplicationManager` 新增 `isAsync(path, mode)` 与 `execute(action, path, context, mode)`，避免热点路径重复匹配路由。
- **服务器模块支持**：
  - `tinystruct-netty-http-server`（`1.1.15`）将 `isAsync = true` 的 Action 从 Netty 事件循环卸载到专用异步执行器，完整保留请求上下文绑定、模板变量清理与缓冲区引用计数安全。
  - `tinystruct-tomcat-server`（`1.1.15`）在未启用虚拟线程时通过 Servlet `AsyncContext` 异步调度 `isAsync = true` 的 Action。

```java
@Action(value = "delay", description = "异步等待", isAsync = true)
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

### 2. Java 21+ 虚拟线程（`server.virtual_threads`）

- **配置项**：在 `application.properties` 中设置 `server.virtual_threads=true`（默认 `false`），或通过命令行参数 `--server-virtual-threads true` 开启，全面支持 `HttpServer`、`NettyHttpServer`（`1.1.15`）、`TomcatServer`（`1.1.15`）与 `UndertowServer`（`1.1.6`）。
- **兼容 Java 17 字节码**：`ServerExecutorFactory` 在 Java 21+ 运行时通过反射启用 `Executors.newVirtualThreadPerTaskExecutor()`；在 Java 17–20 环境下会输出警告并平滑回退到有界平台线程池。

```properties
server.virtual_threads=true
```

### 3. 全服务器 Clean URL 路由

- 当启用 `default.url_rewrite=enabled` 时，`/user/42` 等干净路径在 `HttpServer`、`NettyHttpServer`、`TomcatServer` 与 `UndertowServer` 上均按 `/?q=user/42` 一致路由。
- 各服务器处理器会保留 Action 已设置的 `Content-Type` 响应头，不再被 `text/html` 覆盖。

### 4. Dispatcher JDK 21 升级引导

- `bin/dispatcher` 与 `bin/dispatcher.cmd` 启动时会检测当前 JDK 主版本号。
- 在交互式终端且 JDK < 21 时，会提示虚拟线程需要 JDK 21+ 并询问是否在项目目录 `jdk-21/` 中安装本地 OpenJDK 21（Temurin LTS，默认 `N`）。
- 用户可随时通过 `bin/dispatcher --upgrade-jdk`（Windows：`bin\dispatcher.cmd --upgrade-jdk`）稍后升级，或通过 `--skip-jdk-check` / `TINYSTRUCT_SKIP_JDK_CHECK=1` 跳过检查。
- 未检测到任何 JDK 时的自动安装默认升级为 Temurin 21 LTS（同时继续兼容已有 `jdk-17/` 目录）。

### 5. 安全加固与依赖瘦身

- **`lettuce-core` 改为可选依赖**：`tinystruct` 的 `pom.xml` 将 `io.lettuce:lettuce-core` 标记为 `<optional>true</optional>`，不使用 Redis 的下游项目不再传递引入 Lettuce、Reactor 与 Netty。如需使用 `RedisServer`、`RedisSession`、`RedisSessionRepository` 或 `DistributedRedisLock`，请在应用 `pom.xml` 中显式声明 `io.lettuce:lettuce-core`。
- **升级 Netty 至 4.2.21.Final**：`io.netty:netty-bom` 在核心框架与 `tinystruct-netty-http-server` 中统一升级至 `4.2.21.Final`。
- **JWT 解压防护**：`JWTManager` 在解析签名令牌前清空内置压缩编解码器（`DEF`/`GZIP`），缓解无限解压拒绝服务风险（`CVE-2026-142242`）。

---

### 升级到 1.8.1

在项目的 `pom.xml` 中更新依赖版本：

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.1</version>
</dependency>
```

配套服务器模块版本：
- `tinystruct-netty-http-server`：`1.1.15`
- `tinystruct-tomcat-server`：`1.1.15`
- `tinystruct-undertow-server`：`1.1.6`
