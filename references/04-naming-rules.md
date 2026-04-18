# Naming Rules

## General Form

Use lowercase words separated by underscores for functions, variables, fields, files, and non-macro identifiers.

Use uppercase words separated by underscores for macros, enum constants, and compile-time constants expressed as macros.

## Module Prefix

Use a short stable module prefix for externally visible names:

```c
uart_open
uart_close
uart_read
uart_config_t
UART_MAX_BAUDRATE
```

Private `static` helpers may omit the prefix only when the file is already small and the name remains unambiguous. Prefer keeping the prefix in larger files.

## Function Names

Name functions as `verb_noun` or `verb_noun_detail`.

Good verbs:

- `init`, `deinit`
- `open`, `close`
- `start`, `stop`
- `enable`, `disable`
- `read`, `write`
- `get`, `set`
- `parse`, `build`
- `alloc`, `free`
- `lock`, `unlock`
- `handle`, `process`
- `validate`, `check`

Good:

```c
init_uart
read_sensor
parse_frame
set_motor_speed
validate_config
```

Avoid:

```c
uartInit
sensorRead
do_it
process
handle
func1
```

Use `get_` for cheap retrieval without side effects. Use `read_` when hardware, I/O, memory-mapped state, or a stream is involved.

## Variable Names

Name variables descriptively, preferably as qualifier plus noun. The qualifier can be an adjective, role, unit, state, or ownership marker.

Good:

```c
valid_len
active_state
next_node
rx_buffer
retry_count
timeout_ms
owned_buf
free_slot
```

Avoid:

```c
p
tmp
data
flag
len
buf
```

Short names are acceptable only for tight local idioms:

- `i`, `j` for small loop indexes.
- `ret` for a function return status.
- `err` for an error code.
- `pos` for an iterator position.

## Parameter Names

- Use `const` for input pointers that are not modified.
- Prefix output parameters with `out_` when the direction is not obvious.
- Include units in names: `timeout_ms`, `period_us`, `size_bytes`.
- Include capacity for buffers: `buf_size`, `dst_size`, `payload_len`.

Good:

```c
int parse_frame(const uint8_t *rx_buffer, size_t rx_len,
                frame_t *out_frame);
```

## Type Names

Use typedefs with required suffixes:

- Enum typedefs end in `_e`.
- Struct, union, handle, callback, and scalar typedefs end in `_t`.

Good:

```c
typedef enum uart_state {
	UART_STATE_IDLE,
	UART_STATE_BUSY,
	UART_STATE_ERROR,
} uart_state_e;

typedef struct uart_config {
	uint32_t baudrate;
	uint8_t data_bits;
} uart_config_t;
```

Avoid:

```c
typedef enum uart_state uart_state_t;
typedef struct uart_config uart_config;
typedef struct uart_config *uart_handle_t; /* Avoid hidden pointer typedef unless opaque by design. */
```

## Macro Names

Macros must be uppercase with underscores:

```c
#define UART_MAX_RETRY 3
#define UART_RX_BUF_SIZE 128
```

Macro names must include a module prefix unless they are generic local helpers such as `ARRAY_SIZE`.

## Boolean Names

For boolean variables, prefer names that read as predicates:

```c
bool valid_frame;
bool active_link;
bool ready_state;
```

Avoid double negatives:

```c
bool not_invalid;
bool disable_not_needed;
```
