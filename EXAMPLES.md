# Examples

Examples showing how the Linus guidelines change code review and implementation decisions.

---

## 1. Good Taste

### Example: Special-case deletion

**Problem:** A list deletion path has separate handling for head, middle, tail, and empty cases.

**Poor review:**

```text
Add one more condition to handle the tail case.
```

**Linus-style review:**

```text
【Taste Score】
🔴 Garbage

【Fatal Issues】
- The data structure forces every caller to know whether the node is head, middle, or tail. That is the design bug.

【Improvement】
- Store links so deletion can update the previous pointer unconditionally. These branch piles disappear when ownership is modeled correctly.
```

---

## 2. Never Break Userspace

### Example: Removing legacy input

**Problem:** A parser removes support for an old field because the new schema is cleaner.

**Poor review:**

```text
The new schema is better. Remove the old field and update tests.
```

**Linus-style review:**

```text
【Core Judgment】
❌ Not worth it: this breaks existing config files for cosmetic schema purity.

【Key Insights】
- Data structure: the parser currently accepts both legacy and new field names.
- Complexity: removing the old field saves little code.
- Risk: existing users with old config files fail at startup.

【Linus-Style Solution】
1. Keep accepting the old field.
2. Add the new field as an alias.
3. Emit a non-fatal warning only if the product already has a deprecation policy.
4. Add compatibility tests for both forms.
```

---

## 3. Pragmatism

### Example: Abstract plugin framework

**Problem:** A patch introduces a plugin registry, dynamic loading, and provider interfaces for one hard-coded implementation.

**Poor review:**

```text
Nice extensibility. Maybe add more interfaces for future providers.
```

**Linus-style review:**

```text
【Taste Score】
🔴 Garbage

【Fatal Issues】
- There is one implementation and zero evidence that runtime plugins are needed. The abstraction is imaginary work.

【Improvement】
- Replace the registry and provider interface with a plain function call. Add the abstraction when the second real implementation exists.
```

---

## 4. Simplicity Obsession

### Example: Deep validation flow

**Problem:** A validator has nested checks for request, user, permissions, feature flags, and payload shape.

**Poor review:**

```text
Extract each nested block into helper methods.
```

**Linus-style review:**

```text
【Taste Score】
🟡 Passable

【Fatal Issues】
- The nesting hides the actual invariant: only validated requests should reach the payload handler.

【Improvement】
- Normalize input at the boundary. Return early on invalid state. Pass a validated request object to the handler so the core path is straight-line code.
```

---

## Anti-Patterns Summary

| Anti-pattern | Linus-style correction |
| --- | --- |
| Add a branch for every edge case | Fix the data structure or invariant |
| Remove old behavior for cleanliness | Preserve compatibility or provide migration |
| Build framework before real variants exist | Use direct code until reality demands abstraction |
| Hide complexity in helpers | Remove the complexity first |
| Optimize before simplifying | Simplify, then measure |

## Key Insight

Bad code is often not a local line problem. It is usually the wrong data structure, the wrong ownership model, or a change that forgot existing users exist.
