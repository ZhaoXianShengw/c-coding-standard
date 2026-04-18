# Comments and Documentation

## Naming Before Comments

Prefer a clear name over a comment that explains a vague name.

Good:

```c
size_t valid_payload_len;
bool active_link;
```

Bad:

```c
size_t len; /* valid payload length */
bool flag; /* link is active */
```

## What To Comment

Comment:

- Hardware quirks.
- Protocol invariants.
- State machine transitions.
- Locking rules.
- Ownership transfer.
- Error recovery decisions.
- Intentional deviations from this standard.
- Non-obvious performance constraints.

Do not comment:

- Direct translations of code.
- Obvious assignments.
- Stale history that belongs in version control.

## Public API Documentation

For public APIs, include concise comments that cover:

- What the API does.
- Parameter direction and ownership.
- Units and buffer sizes.
- Return values.
- Caller context restrictions.

Example:

```c
/**
 * uart_read - read bytes from the UART RX buffer
 * @uart: UART instance returned by uart_open()
 * @rx_buffer: destination buffer
 * @buf_size: size of @rx_buffer in bytes
 * @out_len: number of bytes copied on success
 *
 * Return: 0 on success or a negative error code.
 */
int uart_read(uart_t *uart, uint8_t *rx_buffer, size_t buf_size,
	      size_t *out_len);
```

Use kernel-doc style for Linux kernel code when the surrounding subsystem uses it.

## TODO Comments

TODO comments must include a reason or condition:

```c
/* TODO: replace polling with IRQ once board rev B routes the interrupt. */
```

Avoid:

```c
/* TODO: fix later */
```

## Comment Maintenance

When changing code, update comments in the same area. A wrong comment is worse than no comment.

## File Headers

Follow repository license and copyright conventions. Do not add new banners that conflict with existing style.
