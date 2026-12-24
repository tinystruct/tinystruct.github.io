# Configuration in tinystruct

This guide explains how to configure tinystruct applications using properties files and the Configuration API.

## Configuration Basics

tinystruct uses a simple key-value configuration system that is loaded from properties files. The configuration is accessible throughout your application via the `getConfiguration()` method in the `AbstractApplication` class.

## Configuration Files

By default, tinystruct looks for a file named `config.properties` in the classpath. You can also specify a different configuration file when starting your application.

### Basic Configuration File

```properties
# Application settings
application.name=MyApp
application.mode=development

# Server settings
server.port=8080
server.host=localhost

# Database settings
driver=org.h2.Driver
database.url=jdbc:h2:~/test
database.user=sa
database.password=
database.connections.max=10

# Default settings
default.file.encoding=UTF-8
default.home.page=welcome
default.reload.mode=true
default.date.format=yyyy-MM-dd HH:mm:ss

# Error handling
default.error.process=false
default.error.page=error

# HTTP configuration
default.http.max_content_length=4194304
```

## Accessing Configuration

### In Application Code

```java
public class MyApp extends AbstractApplication {
    @Override
    public void init() {
        // Get configuration values
        String appName = getConfiguration().get("application.name");
        int port = Integer.parseInt(getConfiguration().get("server.port"));
        boolean devMode = "development".equals(getConfiguration().get("application.mode"));
        
        // Use configuration values
        System.out.println("Starting " + appName + " on port " + port);
        
        if (devMode) {
            System.out.println("Running in development mode");
        }
    }
}
```

### Default Values

You can provide default values when accessing configuration properties:

```java
String encoding = getConfiguration().get("default.file.encoding", "UTF-8");
int maxConnections = Integer.parseInt(getConfiguration().get("database.connections.max", "5"));
```

## Environment-Specific Configuration

You can create different configuration files for different environments:

### Development Configuration

```properties
# config.dev.properties
application.mode=development
server.port=8080
logging.level=DEBUG
```

### Production Configuration

```properties
# config.prod.properties
application.mode=production
server.port=80
logging.level=INFO
```

### Loading Environment-Specific Configuration

```java
public class MyApp extends AbstractApplication {
    @Override
    public void init() {
        String env = System.getProperty("env", "dev");
        getConfiguration().load("config." + env + ".properties");
        
        System.out.println("Loaded configuration for " + env + " environment");
    }
}
```

## Dynamic Configuration

You can update configuration values at runtime:

```java
@Action("set-config")
public String setConfig(String key, String value) {
    getConfiguration().set(key, value);
    return "Configuration updated: " + key + " = " + value;
}
```

## Configuration API

### Loading Configuration

```java
// Load from default location
getConfiguration().load();

// Load from specific file
getConfiguration().load("custom-config.properties");

// Load from URL
getConfiguration().load(new URL("http://config-server/app-config.properties"));
```

### Getting Configuration Values

```java
// Get string value
String value = getConfiguration().get("key");

// Get string value with default
String value = getConfiguration().get("key", "default");

// Get integer value
int intValue = getConfiguration().getInt("key");

// Get integer value with default
int intValue = getConfiguration().getInt("key", 0);

// Get boolean value
boolean boolValue = getConfiguration().getBoolean("key");

// Get boolean value with default
boolean boolValue = getConfiguration().getBoolean("key", false);
```

### Setting Configuration Values

```java
// Set string value
getConfiguration().set("key", "value");

// Set integer value
getConfiguration().set("key", 123);

// Set boolean value
getConfiguration().set("key", true);
```

### Checking Configuration

```java
// Check if key exists
boolean exists = getConfiguration().contains("key");

// Get all configuration keys
Set<String> keys = getConfiguration().keySet();

// Get configuration as Properties object
Properties props = getConfiguration().getProperties();
```

## Common Configuration Properties

### Application Settings

| Property | Description | Default |
|----------|-------------|---------|
| application.name | Application name | - |
| application.mode | Application mode (development, production) | development |
| application.version | Application version | - |
| default.generate.agent_files | Generate `AGENTS.md`, `CLAUDE.md`, and the `tinystruct-patterns` skill when missing (v1.7.40+) | true |

### Server Settings

| Property | Description | Default |
|----------|-------------|---------|
| server.port | HTTP server port | 8080 |
| server.host | HTTP server bind address | localhost |
| server.name | Valid host header for security (v1.7.29+) | - |
| server.context | Server context path | / |
| server.threads | Server thread pool size | 10 |
| server.read.timeout | Socket read timeout in ms (v1.7.29+) | - |
| server.connect.timeout | Socket connect timeout in ms (v1.7.29+) | - |
| default.server.threads.max | Maximum HTTP worker threads (v1.8.0+) | 200 |
| default.http.max_content_length | Maximum request body in bytes; larger bodies get HTTP 413 (v1.8.0+) | 4194304 |
| server.virtual_threads | Enable Java 21+ virtual threads for HTTP request / async action processing; falls back to platform threads on Java < 21 (v1.8.1+) | false |
| session.max.count | Maximum in-memory sessions; least recently used sessions are evicted past the cap (also `-Dtinystruct.session.max`) (v1.8.4+) | 10000 |
| sse.max.clients | Maximum concurrent SSE clients; more connections get HTTP 503 (also `-Dtinystruct.sse.max.clients`) (v1.8.4+) | 1000 |

### CORS Settings

| Property | Description | Default |
|----------|-------------|---------|
| cors.allowed.origins | Comma-separated allowed origins; unset, empty or `*` sends `Access-Control-Allow-Origin: *` (v1.8.4 behavior) | - |
| cors.allow.credentials | Send `Access-Control-Allow-Credentials: true`; requires an explicit `cors.allowed.origins` list, otherwise no CORS headers are sent (v1.8.4 behavior) | false |
| cors.allowed.methods | Methods allowed in preflight responses | GET,POST,PUT,DELETE,OPTIONS,PATCH |
| cors.allowed.headers | Request headers allowed in preflight responses | Content-Type,Authorization,Mcp-Session-Id,Mcp-Conversation-Id |
| cors.preflight.maxage | Preflight cache time in seconds | 3600 |
| cors.exposed.headers | Response headers exposed to clients; omitted when empty | - |

### Security Settings

| Property | Description | Default |
|----------|-------------|---------|
| jwt.issuer | Issuer string for JWT validation (v1.7.29+) | - |
| jwt.expiration | JWT expiration time in seconds (v1.7.29+) | 3600 |
| jwt.clock.skew.seconds | Allowed clock skew in seconds when validating JWT timestamps (v1.8.4+) | 0 |
| rsa.private.key | Path to RSA private key (v1.7.29+) | - |
| rsa.public.key | Path to RSA public key (v1.7.29+) | - |
| security.token.guard.enabled | Enable pre-authentication token validation (`TokenGuard`) (v1.7.39+) | true |
| security.token.guard.max-length | Maximum allowed token character length (v1.7.39+) | 4096 |
| security.token.guard.reject-malformed | Reject invalid Base64 padding, control chars, and malformed JWT structures (v1.7.39+) | true |
| security.token.guard.pattern-detection | Enable regex deny-pattern evaluation (v1.7.39+) | false |
| security.token.guard.block-patterns | Comma-separated list of regex patterns to block (v1.7.39+) | - |
| template.javascript.enabled | Run `<javascript>` template blocks in a sandbox with no Java access; `false` strips them without running (v1.8.4+) | true |
| dispatcher.remote.token | Token required to start and call the remote dispatcher (`--allow-remote-access`); also `--remote-token` or `TINYSTRUCT_REMOTE_TOKEN` (v1.8.4+) | - |
| dispatcher.remote.bind | Bind address of the remote dispatcher; also `--remote-bind` (v1.8.4+) | 127.0.0.1 |
| dispatcher.remote.allowed.commands | Comma-separated commands remote callers may run; `install` must be listed to allow remote install (v1.8.4+) | say |

### Network Settings

| Property | Description | Default |
|----------|-------------|---------|
| net.allowed.protocols | Comma-separated URL protocols accepted by `URLHandlerFactory` (v1.8.4+) | http,https |
| http.ssrf.protection | Block outbound `HTTPHandler` requests to loopback, private and other internal addresses, checking every redirect (v1.8.4+) | false |
| http.max.response.bytes | Maximum `HTTPHandler` response body in bytes, after decompression (v1.8.4+) | 52428800 |
| net.max.response.bytes | Maximum `FileHandler` / `FTPHandler` content in bytes (v1.8.4+) | 52428800 |
| net.file.base.dir | Directory that confines `FileHandler` reads; unrestricted when unset (v1.8.4+) | - |

### Database Settings

| Property | Description | Default |
|----------|-------------|---------|
| driver | JDBC driver class | - |
| database.url | Database URL | - |
| database.user | Database username | - |
| database.password | Database password | - |
| database.connections.max | Maximum database connections | 10 |

### Default Settings

| Property | Description | Default |
|----------|-------------|---------|
| default.file.encoding | Default file encoding | UTF-8 |
| default.home.page | Default home page | - |
| default.reload.mode | Enable reload mode | false |
| default.date.format | Default date format | yyyy-MM-dd HH:mm:ss |
| default.error.process | Enable error processing | false |
| default.error.page | Default error page | error |
| default.http.max_content_length | Maximum HTTP content length | 4194304 |

### Distributed Lock Settings

| Property | Description | Default |
|----------|-------------|---------|
| distributed.lock.timeout | Lock acquisition wait timeout in ms for `DistributedHashMap` (v1.7.38+) | 5000 |
| distributed.lock.file.timeout | Whole-file lock wait timeout in ms for `Watcher` on `.lock` (v1.7.38+) | 5000 |
| redis.lock.ttl.ms | Lease time in ms of a `DistributedRedisLock` (v1.8.4+) | 30000 |

### Logging Settings

| Property | Description | Default |
|----------|-------------|---------|
| logging.override | Override logging configuration | false |
| handlers | Log handlers | java.util.logging.ConsoleHandler, java.util.logging.FileHandler (v1.7.38+) |
| java.util.logging.ConsoleHandler.level | Console handler log level | FINE |
| java.util.logging.ConsoleHandler.formatter | Console handler formatter | org.tinystruct.system.logging.LogFormatter |
| java.util.logging.ConsoleHandler.encoding | Console handler encoding | UTF-8 |
| java.util.logging.FileHandler.pattern | File handler output pattern (v1.7.36+) | logs/tinystruct-%g.log |
| java.util.logging.FileHandler.limit | Max bytes per log file before rotating (v1.7.36+) | 10485760 |
| java.util.logging.FileHandler.count | Number of rotated log files to keep (v1.7.36+) | 5 |
| java.util.logging.FileHandler.level | File handler log level (v1.7.36+) | INFO |
| java.util.logging.FileHandler.formatter | File handler formatter (v1.7.36+) | org.tinystruct.system.logging.LogFormatter |
| java.util.logging.FileHandler.encoding | File handler encoding (v1.7.36+) | UTF-8 |

### AI/MCP Settings

| Property | Description | Default |
|----------|-------------|---------|
| mcp.auth.token | MCP authentication token; also required for SSE connections since v1.8.4. When unset, a random token is generated at startup | - |

## Best Practices

1. **Environment Variables**: Use environment variables for sensitive information like database passwords.

2. **Configuration Hierarchy**: Implement a configuration hierarchy (default → environment-specific → command-line overrides).

3. **Validation**: Validate configuration values at startup to fail fast if required properties are missing.

4. **Documentation**: Document all configuration properties used by your application.

5. **Defaults**: Provide sensible defaults for optional configuration properties.

## Next Steps

- Learn about [Database Integration](database.md)
- Explore [Advanced Features](advanced-features.md)
- Check out [Best Practices](best-practices.md)
