# Pointers, Arrays, Strings, and Memory

## Pointer Rules

- Validate pointer parameters unless the API contract guarantees non-NULL and the caller is internal.
- Use `const` for data that must not be modified.
- Keep ownership explicit: borrowed, transferred, retained, or returned.
- Do not perform pointer arithmetic outside a single array object.
- Do not cast away `const`.
- Do not use `void *` when a typed pointer is available.

## Arrays

Remember that array parameters decay to pointers:

```c
int parse_data(uint8_t data[16]); /* Still a pointer parameter. */
```

Always pass length explicitly:

```c
int parse_data(const uint8_t *data, size_t data_len);
```

Use `ARRAY_SIZE(array)` only where `array` is an actual array in the same scope, not a pointer.

## Buffer Sizes

For every destination buffer, know:

- Pointer.
- Capacity in bytes or elements.
- Current valid length.
- Required termination if it is a string.
- Truncation behavior.

Use names that make this obvious:

```c
char name_buf[NAME_MAX_LEN];
size_t name_size;
size_t valid_len;
```

## String Safety

Do not call unbounded string functions on external or variable data:

- Avoid `strcpy`, `strcat`, `sprintf`, and unchecked `strlen`.
- In Linux kernel code, prefer `strscpy`, `strtomem`, `memtostr`, `scnprintf`, and related bounded helpers.
- In portable C, prefer project wrappers such as `safe_strcpy`, `snprintf`, or explicit bounded copy with forced NUL termination.
- Treat `strncpy` as a bounded memory-copy-like function, not a safe string API. It may omit NUL termination and may pad the destination.

If `strncpy` must be used:

```c
strncpy(dst, src, dst_size - 1);
dst[dst_size - 1] = '\0';
```

Also check `dst_size > 0` before subtracting.

## Memory Copy

- Use `memcpy` only when source and destination do not overlap.
- Use `memmove` when overlap is possible.
- Use `memset` only on plain storage where byte fill is valid.
- Do not use `memset` to initialize non-zero integer or pointer fields except to zero an object.
- Prefer typed assignment for structs when semantics are clear.

## Dynamic Memory

For embedded code, avoid heap allocation after initialization unless the project explicitly allows it.

When dynamic allocation is used:

- Check allocation failure.
- Define the owner that frees memory.
- Free on every error path.
- Avoid ownership ambiguity across callbacks.
- In kernel code, use the appropriate GFP flags and context-safe allocator.

## Integer and Size Safety

- Use `size_t` for object sizes and indexes into memory buffers.
- Use fixed-width types for hardware registers and wire formats.
- Check multiplication and addition before allocation or copy sizes.
- Avoid signed/unsigned comparison bugs.
- Do not truncate lengths into smaller integer types without validation.

## Defensive APIs

Design APIs so misuse is harder:

- Pass buffer capacity with the buffer.
- Return the required size or actual written size where useful.
- Use `out_` parameters for outputs.
- Document whether truncation is success or error.
- Prefer enums for modes and states instead of magic integers.
