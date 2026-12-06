# What's New in tinystruct 1.8.0

This document highlights the changes introduced in tinystruct version 1.8.0, focusing on security hardening (SQL identifiers, XML parsing, template escaping and sessions), bounded per-request resources, data-layer fixes and reliable `sql-execute` scripts.

1.8.0 changes several defaults. Read [Behavior changes](#behavior-changes) before you upgrade.

For earlier changes, see [What's New in 1.7.40](whats-new-1.7.40.md) and [What's New in 1.7.39](whats-new-1.7.39.md).

---

## Behavior changes

- **Templates escape values by default**: every template variable is HTML-escaped. Wrap markup your application produced or sanitized in `HtmlVariable` to insert it unescaped. Never wrap request parameters or other user input.
- **Server-issued session ids only**: a session id chosen by the client is rejected, and the server issues a new 32-character hex id. Call `request.regenerateSession()` (or `SessionManager.regenerateSession(oldId)`) when the privilege level changes, for example at login.
- **Request body limit**: request bodies larger than `default.http.max_content_length` (default `4194304` bytes, 4 MB) are rejected with HTTP 413.
- **Error status codes**: malformed arguments return 400 instead of 500, and a status set by the action is kept. Outside `system.environment=development`, 5xx responses carry a generic `Internal Server Error` body; the full error is still logged.
- **Settings are saved explicitly**: `Settings.set()` and `remove()` change only the in-memory values. Call `saveProperties()` to write them; the file is written atomically.
- **SQL identifiers are allow-listed**: table, column and `ORDER BY` identifiers are validated by `SQLIdentifier` at every boundary. Code that passed arbitrary text as an identifier can now be rejected. `setRequestFields` accepts plain columns, simple aggregates such as `COUNT(*)`, and `AS` aliases.
- **CLI exit code**: `bin/dispatcher` exits with status 1 when a CLI action fails. Scripts and CI jobs that ignored failures will now see them.

## Highlights of 1.8.0

### 1. SQL Injection Defense

- **`SQLIdentifier` allow-list**: `requireTable`, `requireColumn`, `requireOrderTerm` and `requireProjection` validate identifiers against the mapped columns, following the OWASP guidance for identifiers that cannot be bound as parameters.
- **Defense in depth**: `SQLInjectionDetector` stays in place as a second check.
- **Parameterized SQL Server inserts**: the SQL Server repository now binds values as parameters.

### 2. `sql-execute` Scripts

- **Fail fast**: a script stops at the first failing statement and reports `Statement N failed: ...` with a preview of the statement. Statements that already ran stay committed.
- **Queries print rows**: `SELECT` statements in a script or in `--sql` print their rows and `R row(s) returned`, using the same layout as `sql-query`.
- **`SQLScriptSplitter`**: scripts are split correctly around block comments, trailing `--` comments, `"..."` and backtick identifiers, `$$`/`$tag$` bodies, multi-line strings and MySQL `DELIMITER` sections.
- **Checks before connecting**: a missing `--sql-file` or missing arguments are reported before any database connection is opened.

### 3. XML and Template Hardening

- **XXE protection**: every `Document` parse entry point disables external entities and resolves only the bundled DTDs.
- **Host header validation** and per-request template variables that are cleared around each HTTP request.

### 4. Bounded Per-Request State

- **Container**: a lock-free `ConcurrentHashMap` with batched LRU eviction, capped by `-Dtinystruct.container.max` (default 10000 entries).
- **HTTP server**: a bounded executor (`default.server.threads.max`, default 200), a language allow-list for the request language, and SSE clients that are deregistered on disconnect and closed on shutdown.
- **ActionRegistry**: copy-on-write action lists and atomic per-group registration replace `synchronized`.

### 5. Data Layer Fixes

- `DatabaseOperator` closes every statement it opens and restores the catalog; the SQL root cause is kept in exceptions.
- `ConnectionManager` loops past stale pooled connections until it finds a valid one.
- Conditions are no longer lowercased.

### 6. Dispatcher

- `bin/dispatcher` and `bin/dispatcher.cmd` fall back to a local `jdk-17` folder, or download Adoptium Temurin 17 into the project root, when neither `JAVA_HOME` nor `PATH` provides a usable JDK.

---

### Updating to 1.8.0

Update your `pom.xml` dependency version:

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.0</version>
</dependency>
```

Then check the [Behavior changes](#behavior-changes) list, especially templates that render HTML from variables and scripts that rely on the dispatcher exit code.