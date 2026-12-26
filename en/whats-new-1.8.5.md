# What's New in tinystruct 1.8.5

This document highlights the changes introduced in tinystruct version 1.8.5, a performance release that makes JSON parsing in `Builder` and `Builders` about five times faster. Numbers are parsed without throwing exceptions, and `parseStrict` checks and builds the document in a single pass.

1.8.5 has no API or behavior changes. For valid and invalid input alike, `parse` and `parseStrict` return the same results and error messages as in 1.8.4.

For earlier changes, see [What's New in 1.8.4](whats-new-1.8.4.md) and [What's New in 1.8.3](whats-new-1.8.3.md).

---

## Highlights of 1.8.5

### 1. Number Parsing Without Exceptions (`Builder`)

- **One scan per number**: a single scan checks the token's shape, tells an integer from a fraction, and then parses it once. 1.8.4 tried `Integer.parseInt`, `Long.parseLong` and `BigDecimal` in turn and caught a `NumberFormatException` after each failed attempt, so every `long` threw once and every fraction twice. On number-heavy documents those exceptions cost more than the rest of parsing.
- **Same value types as before**: `Integer` within the `int` range, `Long` within the `long` range, `BigDecimal` otherwise. Leading zeros, non-ASCII digits (`Character.isDigit`) and the tokens that lenient `parse()` keeps as text behave as in 1.8.4.
- Both `parse()` and `parseStrict()` use the new number parser.

### 2. Single-Pass `parseStrict` (`Builder` & `Builders`)

- **Check and build together**: `parseStrict` now checks RFC 8259 and builds the document in the same pass. 1.8.4 validated the text first and then ran the lenient parser over it again.
- **Same result as `parse()` for valid JSON**: the same `Builder`/`Builders` shape, value types, key order and `getClosedPosition()`.
- **All or nothing**: the target `Builder` or `Builders` changes only when the whole text is accepted. The root's members or elements are collected first and added at the end.
- **No stack overflow on deep input**: the parser is iterative and keeps its own container stack, so deeply nested input cannot overflow the thread's stack. The `maxDepth` limit still applies.
- **Unchanged errors**: error messages and their indexes are the same as in 1.8.4. A valid number too large for `BigDecimal` is still reported only after the syntax check.

```java
Builder body = new Builder();
body.parseStrict(json);          // RFC 8259 check and build in one pass

Builders items = new Builders();
items.parseStrict(jsonArray, 64); // optional depth limit, from 1 to 1000
```

### 3. Benchmark

Measured on the HttpArena JSON corpus (4,096 bodies, 13 KB average), time per request:

| Method | 1.8.4 | 1.8.5 |
|--------|-------|-------|
| `parseStrict` | 1,150 µs | 210 µs |
| `parse` (lenient) | 1,035 µs | 214 µs |

Parity with 1.8.4 was checked on 114,944 inputs (the corpus, edge cases and single-character mutations) for both root types and two depth limits, with no differences.

---

### Updating to 1.8.5

Update your `pom.xml` dependency version:

```xml
<dependency>
    <groupId>org.tinystruct</groupId>
    <artifactId>tinystruct</artifactId>
    <version>1.8.5</version>
</dependency>
```

Then regenerate `bin/dispatcher` / `bin/dispatcher.cmd` with `bin/dispatcher update`, or remove them and run:

```bash
java -cp <path-to-tinystruct-1.8.5.jar> org.tinystruct.system.Dispatcher --version
```

If you are upgrading from 1.8.3 or earlier, read the [behavior changes in 1.8.4](whats-new-1.8.4.md#behavior-changes) first.
