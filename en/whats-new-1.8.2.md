# What's New in tinystruct 1.8.2

This document highlights the changes introduced in tinystruct version 1.8.2, focusing on faster request dispatch, opt-in shared application instances for stateless APIs, strict RFC 8259 JSON parsing (`parseStrict`), and core runtime improvements.

For earlier changes, see [What's New in 1.8.1](whats-new-1.8.1.md) and [What's New in 1.8.0](whats-new-1.8.0.md).

---

## Highlights of 1.8.2

### 1. Faster Request Dispatch & Routing

- **Pre-adapted `Action` invocation**: `org.tinystruct.application.Action` now pre-adapts `MethodHandle.invokeExact` handles and pre-classifies method parameters at registration time, reducing per-request reflection and binding overhead.
- **Clearer HTTP error semantics**: Argument conversion failures continue to map to `400 Bad Request`, while exceptions thrown by the action method itself remain `500 Internal Server Error`.
- **`ActionRegistry` fast paths**: Added static-path and integer-suffix fast paths for route matching, takes bound arguments directly from the chosen route, and always returns a copy. Calling `setPathRule` automatically recomputes the compiled pattern and fast paths.
- **Faster `Mode.fromName`**: Added a fast path for resolving `Action.Mode` by name.

### 2. Opt-In Shared Application Instance (`setSharedInstance(true)`)

- **Zero-clone dispatch for stateless apps**: By default, each session (and language) receives its own cloned instance of an application. Stateless API applications (typically with `setTemplateRequired(false)` and no per-request or per-user state stored in instance fields) can now call `setSharedInstance(true)` in `init()`.
- **Behavior & thread safety**: When enabled (`isSharedInstance() == true`), requests matching the application's own locale execute directly on the single registered instance, avoiding a per-request clone and cache lookup. Because all concurrent requests share the instance's fields, read request-specific data from `getContext()` (thread-local) or the session.
- **Bounded `Locale` cache**: `AbstractApplication` caches parsed `Locale` instances in a bounded cache to avoid repeated regex splits and `Locale.Builder` allocations.

```java
public class ApiApp extends AbstractApplication {
    @Override
    public void init() {
        setTemplateRequired(false);
        setSharedInstance(true);
    }

    @Action("health")
    public String health() {
        return "ok";
    }
}
```

### 3. Strict RFC 8259 JSON Parsing (`parseStrict`)

- **Opt-in strict mode on `Builder` and `Builders`**: Added `parseStrict(String)` and `parseStrict(String, int maxDepth)` to validate untrusted JSON against the RFC 8259 grammar in a single iterative pass (`StrictStruct`) before building the parsed structure.
- **Safe failure semantics**: Invalid inputs—such as trailing commas (`{"a":1,}`), missing array elements (`[1,,2]`), malformed literals (`[tru]`), trailing content after the root value, or nesting deeper than `maxDepth` (default `1000`, valid range `1`–`1000`)—throw `ApplicationException` with the offending character index and leave the target unchanged.
- **Backwards-compatible**: Valid JSON parses identically to `parse(String)`, and both `parse(String)` and the `Struct` interface remain unchanged. Covers all `JSONTestSuite` `n_` rejection cases. Note that `parseStrict` checks text (`String`), not raw bytes—decode request bodies as UTF-8 yourself if invalid byte sequences must also be rejected.

```java
Builder body = new Builder();
body.parseStrict(request.body());          // root must be an object; default limit 1000 levels

Builders items = new Builders();
items.parseStrict(jsonArrayString, 32);    // root must be an array; at most 32 levels deep (1 to 1000)
```

### 4. JSON Serialization & Core Runtime Improvements

- **Valid JSON for `Character` & nested arrays**: `Builder` now serializes `Character` elements and nested arrays as valid JSON.
- **Lazy `ApplicationContext` IDs**: Added `ApplicationContext.setIdSupplier(Supplier<String>)` to defer context ID generation until first access, while keeping the ID consistent across all `Map` views (`get`, `containsKey`, `keySet`, `values`, `entrySet`, `size`, etc.).
- **Complete `Settings.version()` tracking**: Added `Settings.version()` to track every in-memory configuration mutation, including direct modifications performed through `getProperties()`.

---

### Updating to 1.8.2

Update your `pom.xml` dependency version:

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.2</version>
</dependency>
```

Then regenerate `bin/dispatcher` / `bin/dispatcher.cmd` with `bin/dispatcher update`, or remove them and run:

```bash
java -cp <path-to-tinystruct-1.8.2.jar> org.tinystruct.system.Dispatcher --version
```
