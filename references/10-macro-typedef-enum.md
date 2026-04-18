# Macros, Typedefs, Enums, and Constants

## Macro Naming

Macros must use uppercase plus underscores:

```c
#define UART_MAX_RETRY 3
#define UART_RX_BUF_SIZE 128
```

Use a module prefix unless the macro is a generic local helper.

## Function-Like Macros

Prefer `static inline` functions over function-like macros when type checking is useful.

If a macro is required:

- Parenthesize arguments.
- Parenthesize the whole expression.
- Do not evaluate arguments more than once.
- Avoid side effects in macro arguments.

Good:

```c
#define UART_ALIGN_UP(value, align) \
	(((value) + ((align) - 1)) & ~((align) - 1))
```

Bad:

```c
#define SQUARE(x) x * x
#define MAX(a, b) ((a) > (b) ? (a) : (b)) /* Re-evaluates arguments. */
```

For Linux kernel code, use existing helpers such as `min`, `max`, `clamp`, `BIT`, `GENMASK`, and `ARRAY_SIZE` where appropriate.

## Constants

- Use `enum` for related integer constants that form a conceptual set.
- Use macros for preprocessor conditionals, bit masks, array sizes, and compile-time configuration.
- Use `static const` for typed constants with storage or address needs.

## Typedefs

This project requires typedefs for project-defined data types.

Rules:

- Enum typedef names end with `_e`.
- Struct, union, opaque, callback, handle, and scalar typedef names end with `_t`.
- Do not use typedefs to hide pointer levels unless the type is intentionally opaque.
- Keep the tag name aligned with the typedef name minus suffix.

Struct:

```c
typedef struct uart_config {
	uint32_t baudrate;
	uint8_t data_bits;
} uart_config_t;
```

Enum:

```c
typedef enum uart_state {
	UART_STATE_IDLE,
	UART_STATE_BUSY,
	UART_STATE_ERROR,
} uart_state_e;
```

Opaque:

```c
typedef struct uart uart_t;
```

Callback:

```c
typedef void (*uart_rx_cb_t)(void *context, const uint8_t *data,
			     size_t data_len);
```

## Enum Constants

Enum constants use uppercase plus underscores and module prefix:

```c
typedef enum motor_state {
	MOTOR_STATE_IDLE,
	MOTOR_STATE_RUNNING,
	MOTOR_STATE_FAULT,
} motor_state_e;
```

Do not rely on enum storage width for binary protocols. Use fixed-width integer fields for wire formats and convert explicitly.

## Bit Masks

Use named masks:

```c
#define UART_CTRL_ENABLE BIT(0)
#define UART_CTRL_PARITY BIT(1)
```

For portable C without `BIT`:

```c
#define BIT(nr) (1UL << (nr))
```

Only define generic helpers if the project does not already provide them.
