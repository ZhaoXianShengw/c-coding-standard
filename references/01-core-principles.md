# Core Principles

## Priority Order

1. Preserve defined C behavior.
2. Prevent memory overwrite, use-after-free, unbounded copy, integer overflow, and invalid pointer lifetime.
3. Keep module boundaries explicit.
4. Keep public APIs small and stable.
5. Keep names precise enough that ordinary code needs few comments.
6. Follow local style when it is already established and not dangerous.

## Linux-Kernel-Aligned Style

Use these kernel-style habits:

- Prefer straightforward C over clever abstraction.
- Use lowercase identifiers with underscores.
- Keep control flow direct and readable.
- Prefer early validation and clear cleanup paths.
- Keep data ownership close to the module that mutates it.
- Avoid generic utility layers that hide the real operation.
- Prefer compile-time checks where practical.

Do not blindly copy kernel-only APIs into portable user-space C. Use kernel APIs in kernel or kernel-adjacent code; use project-provided safe wrappers or standard C equivalents elsewhere.

## Project Overrides

Linux kernel style commonly avoids typedefs for structs. This project does not. Apply these rules:

- `typedef enum ... name_e;`
- `typedef struct ... name_t;`
- Other typedefs such as function pointer or opaque handle types must end with `_t`.
- Do not hide pointer-ness in typedef names unless the type is intentionally opaque.

## C Failure Modes To Avoid

Treat the following as high-severity defects:

- Accessing outside an object or array bounds.
- Returning the address of an automatic object.
- Using uninitialized storage.
- Relying on signed integer overflow.
- Confusing array size with pointer size after parameter decay.
- Writing through a pointer without validating object size and lifetime.
- Using `strncpy` without guaranteeing NUL termination when the target is a string.
- Assuming structure padding, alignment, byte order, or enum width across binary interfaces.
- Evaluating macro arguments with side effects more than once.
- Sharing mutable global state without a concurrency rule.

## Decision Rules

- Prefer a boring explicit implementation over an elegant but fragile one.
- Prefer a small public API and a richer private implementation.
- Prefer names that encode role and unit: `timeout_ms`, `payload_len`, `active_channel`.
- Prefer local variables with narrow scope.
- Prefer `const` for input data that must not be modified.
- Prefer fixed-width integer types for hardware, protocol, storage, and wire formats.
- Prefer project error conventions over inventing new ones.

## Review Stance

When reviewing, lead with concrete behavior risk. Style-only comments are secondary unless the style problem hides a bug, blocks maintenance, or violates an explicit rule.
