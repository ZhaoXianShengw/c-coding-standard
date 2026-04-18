# Variables and State

## Scope

Use the narrowest possible scope:

- Prefer block-local variables.
- Declare variables near first use.
- Keep loop counters inside loops when the compiler mode allows it.
- Keep module state `static` inside one `.c` file.

## Initialization

- Initialize variables before use.
- Prefer explicit initialization over relying on default zeroing unless the object is intentionally static storage.
- Do not use partially initialized structs across calls.
- Use designated initializers for structs with multiple fields.

## Global Variables

Default rule: do not use writable global variables.

If global state is unavoidable:

- Keep it `static` inside the owning module.
- Name it with the module prefix and a descriptive noun.
- Expose behavior through functions, not the variable itself.
- Document initialization order.
- Define the synchronization rule.

Avoid:

```c
int g_state;
extern int uart_state;
```

Prefer:

```c
static uart_state_e uart_active_state;

uart_state_e uart_get_state(void)
{
	return uart_active_state;
}
```

## Constants

- Use `const` for typed read-only objects.
- Use `enum` or macros for compile-time integral constants depending on context.
- Use macros for preprocessor configuration and array sizes required at compile time.
- Prefix constants with the module name.

## Volatile

Use `volatile` only for memory-mapped I/O registers or objects changed by execution contexts the compiler cannot see.

Do not use `volatile` as a locking primitive. For shared data:

- Use locks, atomics, interrupt masking, or kernel synchronization primitives.
- Document the context that protects each shared object.

## Naming

Name variables with semantic role:

```c
size_t valid_len;
uint32_t timeout_ms;
bool active_link;
struct list_head free_list;
```

Do not use type-only names:

```c
uint8_t u8;
char *str;
int num;
```

## Lifetime

- Do not store pointers to stack objects beyond the function call.
- Do not return pointers to automatic objects.
- Do not keep pointers to caller-owned buffers unless the API explicitly transfers or borrows ownership.
- Document ownership for every stored pointer.

## Shared State

For state touched by ISR, worker, task, thread, timer, or callback:

- Identify all writers.
- Identify all readers.
- Define the synchronization primitive.
- Keep critical sections short.
- Avoid calling unknown callbacks while holding locks.
