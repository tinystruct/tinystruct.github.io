# tinystruct 配置

本指南解释如何使用属性文件和配置 API 配置 tinystruct 应用程序。

## 配置基础

tinystruct 使用从属性文件加载的简单键值配置系统。通过 `AbstractApplication` 类中的 `getConfiguration()` 方法，可以在整个应用程序中访问配置。

## 配置文件

默认情况下，tinystruct 在类路径中查找名为 `config.properties` 的文件。您也可以在启动应用程序时指定不同的配置文件。

### 基本配置文件

```properties
# 应用程序设置
application.name=MyApp
application.mode=development

# 服务器设置
server.port=8080
server.host=localhost

# 数据库设置
driver=org.h2.Driver
database.url=jdbc:h2:~/test
database.user=sa
database.password=
database.connections.max=10

# 默认设置
default.file.encoding=UTF-8
default.home.page=welcome
default.reload.mode=true
default.date.format=yyyy-MM-dd HH:mm:ss

# 错误处理
default.error.process=false
default.error.page=error

# HTTP 配置
default.http.max_content_length=4194304
```

## 访问配置

### 在应用程序代码中

```java
public class MyApp extends AbstractApplication {
    @Override
    public void init() {
        // 获取配置值
        String appName = getConfiguration().get("application.name");
        int port = Integer.parseInt(getConfiguration().get("server.port"));
        boolean devMode = "development".equals(getConfiguration().get("application.mode"));
        
        // 使用配置值
        System.out.println("启动 " + appName + " 在端口 " + port);
        
        if (devMode) {
            System.out.println("在开发模式下运行");
        }
    }
}
```

### 默认值

访问配置属性时可以提供默认值：

```java
String encoding = getConfiguration().get("default.file.encoding", "UTF-8");
int maxConnections = Integer.parseInt(getConfiguration().get("database.connections.max", "5"));
```

## 环境特定配置

您可以为不同环境创建不同的配置文件：

### 开发配置

```properties
# config.dev.properties
application.mode=development
server.port=8080
logging.level=DEBUG
```

### 生产配置

```properties
# config.prod.properties
application.mode=production
server.port=80
logging.level=INFO
```

### 加载环境特定配置

```java
public class MyApp extends AbstractApplication {
    @Override
    public void init() {
        String env = System.getProperty("env", "dev");
        getConfiguration().load("config." + env + ".properties");
        
        System.out.println("已加载 " + env + " 环境的配置");
    }
}
```

## 动态配置

您可以在运行时更新配置值：

```java
@Action("set-config")
public String setConfig(String key, String value) {
    getConfiguration().set(key, value);
    return "配置已更新：" + key + " = " + value;
}
```

## 配置 API

### 加载配置

```java
// 从默认位置加载
getConfiguration().load();

// 从特定文件加载
getConfiguration().load("custom-config.properties");

// 从 URL 加载
getConfiguration().load(new URL("http://config-server/app-config.properties"));
```

### 获取配置值

```java
// 获取字符串值
String value = getConfiguration().get("key");

// 获取带默认值的字符串值
String value = getConfiguration().get("key", "default");

// 获取整数值
int intValue = getConfiguration().getInt("key");

// 获取带默认值的整数值
int intValue = getConfiguration().getInt("key", 0);

// 获取布尔值
boolean boolValue = getConfiguration().getBoolean("key");

// 获取带默认值的布尔值
boolean boolValue = getConfiguration().getBoolean("key", false);
```

### 设置配置值

```java
// 设置字符串值
getConfiguration().set("key", "value");

// 设置整数值
getConfiguration().set("key", 123);

// 设置布尔值
getConfiguration().set("key", true);
```

### 检查配置

```java
// 检查键是否存在
boolean exists = getConfiguration().contains("key");

// 获取所有配置键
Set<String> keys = getConfiguration().keySet();

// 获取配置作为 Properties 对象
Properties props = getConfiguration().getProperties();
```

## 常用配置属性

### 应用程序设置

| 属性 | 描述 | 默认值 |
|----------|-------------|---------|
| application.name | 应用程序名称 | - |
| application.mode | 应用程序模式（development、production） | development |
| application.version | 应用程序版本 | - |
| default.generate.agent_files | 当缺失时自动生成 `AGENTS.md`、`CLAUDE.md` 与 `tinystruct-patterns` 技能 (v1.7.40+) | true |

### 服务器设置

| 属性 | 描述 | 默认值 |
|----------|-------------|---------|
| server.port | HTTP 服务器端口 | 8080 |
| server.host | HTTP 服务器绑定地址 | localhost |
| server.name | 用于安全验证的主机头 (v1.7.29+) | - |
| server.context | 服务器上下文路径 | / |
| server.threads | 服务器线程池大小 | 10 |
| server.read.timeout | Socket 读取超时时间 (毫秒) (v1.7.29+) | - |
| server.connect.timeout | Socket 连接超时时间 (毫秒) (v1.7.29+) | - |
| default.server.threads.max | HTTP 工作线程最大数量 (v1.8.0+) | 200 |
| default.http.max_content_length | 请求体最大字节数，超出返回 HTTP 413 (v1.8.0+) | 4194304 |
| server.virtual_threads | 启用 Java 21+ 虚拟线程处理 HTTP 请求/异步 Action，Java < 21 时自动回退到平台线程池 (v1.8.1+) | false |
| session.max.count | 内存会话数量上限，超出后淘汰最近最少使用的会话（也可用 `-Dtinystruct.session.max`）(v1.8.4+) | 10000 |
| sse.max.clients | 并发 SSE 客户端上限，超出的连接返回 HTTP 503（也可用 `-Dtinystruct.sse.max.clients`）(v1.8.4+) | 1000 |

### CORS 设置

| 属性 | 描述 | 默认值 |
|----------|-------------|---------|
| cors.allowed.origins | 逗号分隔的允许来源；未设置、为空或为 `*` 时返回 `Access-Control-Allow-Origin: *`（v1.8.4 行为） | - |
| cors.allow.credentials | 发送 `Access-Control-Allow-Credentials: true`；必须显式配置 `cors.allowed.origins` 列表，否则不发送任何 CORS 头（v1.8.4 行为） | false |
| cors.allowed.methods | 预检响应允许的方法 | GET,POST,PUT,DELETE,OPTIONS,PATCH |
| cors.allowed.headers | 预检响应允许的请求头 | Content-Type,Authorization,Mcp-Session-Id,Mcp-Conversation-Id |
| cors.preflight.maxage | 预检结果缓存时间 (秒) | 3600 |
| cors.exposed.headers | 向客户端暴露的响应头；为空时不发送 | - |

### 安全设置

| 属性 | 描述 | 默认值 |
|----------|-------------|---------|
| jwt.issuer | 用于 JWT 验证的签发者字符串 (v1.7.29+) | - |
| jwt.expiration | JWT 过期时间 (秒) (v1.7.29+) | 3600 |
| jwt.clock.skew.seconds | 校验 JWT 时间戳时允许的时钟偏差 (秒) (v1.8.4+) | 0 |
| rsa.private.key | RSA 私钥路径 (v1.7.29+) | - |
| rsa.public.key | RSA 公钥路径 (v1.7.29+) | - |
| security.token.guard.enabled | 启用预认证 Token 校验防护 (`TokenGuard`) (v1.7.39+) | true |
| security.token.guard.max-length | Token 允许的最大字符长度 (v1.7.39+) | 4096 |
| security.token.guard.reject-malformed | 拒绝非法 Base64 填充、控制字符及畸形 JWT 结构 (v1.7.39+) | true |
| security.token.guard.pattern-detection | 启用正则黑名单匹配 (v1.7.39+) | false |
| security.token.guard.block-patterns | 逗号分隔的 Token 拦截正则列表 (v1.7.39+) | - |
| template.javascript.enabled | 在禁止访问 Java 的沙箱中执行模板 `<javascript>` 块；设为 `false` 时直接移除而不执行 (v1.8.4+) | true |
| dispatcher.remote.token | 启动与调用远程 Dispatcher（`--allow-remote-access`）所需的令牌；也可用 `--remote-token` 或 `TINYSTRUCT_REMOTE_TOKEN` (v1.8.4+) | - |
| dispatcher.remote.bind | 远程 Dispatcher 的绑定地址；也可用 `--remote-bind` (v1.8.4+) | 127.0.0.1 |
| dispatcher.remote.allowed.commands | 逗号分隔的远程可执行命令；允许远程安装需列出 `install` (v1.8.4+) | say |

### 网络设置

| 属性 | 描述 | 默认值 |
|----------|-------------|---------|
| net.allowed.protocols | `URLHandlerFactory` 接受的 URL 协议，逗号分隔 (v1.8.4+) | http,https |
| http.ssrf.protection | 阻止 `HTTPHandler` 向回环、私有及其他内部地址发出请求，并检查每一次重定向 (v1.8.4+) | false |
| http.max.response.bytes | `HTTPHandler` 响应体最大字节数（解压后计算）(v1.8.4+) | 52428800 |
| net.max.response.bytes | `FileHandler` / `FTPHandler` 内容最大字节数 (v1.8.4+) | 52428800 |
| net.file.base.dir | 限制 `FileHandler` 读取范围的目录；未设置时不受限制 (v1.8.4+) | - |

### 数据库设置

| 属性 | 描述 | 默认值 |
|----------|-------------|---------|
| driver | JDBC 驱动类 | - |
| database.url | 数据库 URL | - |
| database.user | 数据库用户名 | - |
| database.password | 数据库密码 | - |
| database.connections.max | 最大数据库连接数 | 10 |

### 默认设置

| 属性 | 描述 | 默认值 |
|----------|-------------|---------|
| default.file.encoding | 默认文件编码 | UTF-8 |
| default.home.page | 默认主页 | - |
| default.reload.mode | 启用重新加载模式 | false |
| default.date.format | 默认日期格式 | yyyy-MM-dd HH:mm:ss |
| default.error.process | 启用错误处理 | false |
| default.error.page | 默认错误页面 | error |
| default.http.max_content_length | 最大 HTTP 内容长度 | 4194304 |

### 分布式锁设置

| 属性 | 描述 | 默认值 |
|----------|-------------|---------|
| distributed.lock.timeout | `DistributedHashMap` 获取锁的等待超时时间 (毫秒) (v1.7.38+) | 5000 |
| distributed.lock.file.timeout | `Watcher` 等待 `.lock` 全文件锁的超时时间 (毫秒) (v1.7.38+) | 5000 |
| redis.lock.ttl.ms | `DistributedRedisLock` 的租约时间 (毫秒) (v1.8.4+) | 30000 |

### 日志设置

| 属性 | 描述 | 默认值 |
|----------|-------------|---------|
| logging.override | 覆盖日志配置 | false |
| handlers | 日志处理器 | java.util.logging.ConsoleHandler, java.util.logging.FileHandler (v1.7.38+) |
| java.util.logging.ConsoleHandler.level | 控制台处理器日志级别 | FINE |
| java.util.logging.ConsoleHandler.formatter | 控制台处理器格式化程序 | org.tinystruct.system.logging.LogFormatter |
| java.util.logging.ConsoleHandler.encoding | 控制台处理器编码 | UTF-8 |
| java.util.logging.FileHandler.pattern | 文件处理器输出路径模式 (v1.7.36+) | logs/tinystruct-%g.log |
| java.util.logging.FileHandler.limit | 单个日志文件轮转大小上限，单位字节 (v1.7.36+) | 10485760 |
| java.util.logging.FileHandler.count | 保留的轮转日志文件数量 (v1.7.36+) | 5 |
| java.util.logging.FileHandler.level | 文件处理器日志级别 (v1.7.36+) | INFO |
| java.util.logging.FileHandler.formatter | 文件处理器格式化程序 (v1.7.36+) | org.tinystruct.system.logging.LogFormatter |
| java.util.logging.FileHandler.encoding | 文件处理器编码 (v1.7.36+) | UTF-8 |

### AI/MCP 设置

| 属性 | 描述 | 默认值 |
|----------|-------------|---------|
| mcp.auth.token | MCP 鉴权令牌；自 v1.8.4 起 SSE 连接也需要该令牌。未设置时启动会生成随机令牌 | - |


## 最佳实践

1. **环境变量**：对敏感信息（如数据库密码）使用环境变量。

2. **配置层次结构**：实现配置层次结构（默认 → 环境特定 → 命令行覆盖）。

3. **验证**：在启动时验证配置值，如果缺少必需属性，则快速失败。

4. **文档**：记录应用程序使用的所有配置属性。

5. **默认值**：为可选配置属性提供合理的默认值。

## 下一步

- 了解[数据库集成](database.md)
- 探索[高级特性](advanced-features.md)
- 查看[最佳实践](best-practices.md)
