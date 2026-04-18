# Module Design

## Cohesion

A module should own one clear responsibility:

- A driver owns one device class or hardware block.
- A parser owns one protocol or frame format.
- A manager owns one resource lifecycle.
- An adapter owns one boundary between two layers.

If a module name needs `and`, split it or rename it around a real concept.

## Coupling

Minimize coupling by depending on interfaces, not internals:

- Call another module through its public header.
- Do not read or write another module's private global state.
- Do not include another module's `_internal.h`.
- Do not expose structure fields just so callers can modify state directly.
- Do not let lower layers call application code directly.

Use callbacks, event queues, notifier chains, or interface tables only when they reduce dependency direction. Do not add callback frameworks for simple direct calls.

## Public API Shape

Keep public APIs small:

- `init` or `open` establishes state.
- `deinit` or `close` releases state.
- `read`, `write`, `get`, `set`, `start`, `stop` expose behavior.
- `config_t` groups related configuration.
- `state_e` exposes only states that callers must observe.

Avoid public APIs that mirror every private field.

## Opaque State

Use opaque state when the module owns invariants:

```c
typedef struct uart uart_t;

int uart_open(uart_t **out_uart, const uart_config_t *config);
void uart_close(uart_t *uart);
```

Use visible structs when callers legitimately allocate them, embed them, or access stable fields.

## Dependency Direction

If two modules need each other, identify the higher-level policy owner:

- Move shared data definitions to a small neutral header only if both truly own the concept.
- Move callbacks upward so lower layers notify rather than command.
- Move hardware-specific code downward into drivers or ports.
- Move product behavior upward into `app`.

## Avoid God Modules

Reject modules that collect unrelated helpers:

- `common`
- `utils`
- `platform`
- `manager`
- `service`

These names are acceptable only when the file has a narrow documented scope, such as `crc_utils.c` or `platform_time.c`.

## Reuse Rule

Follow the user's function-call preference as:

- Keep each function internally simple and avoid unnecessary chains of helper calls.
- Extract helpers when the helper names a real concept, removes duplication, isolates a risky operation, or becomes useful to multiple callers.
- Do not create one-line wrappers that merely rename another function.
- Design stable helpers to be called by many functions when that reduces duplication and centralizes invariants.
