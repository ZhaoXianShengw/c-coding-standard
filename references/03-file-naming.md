# File Naming

## General Rules

- Use lowercase letters, digits, and underscores.
- Do not use spaces, mixed case, Chinese characters, or punctuation in C source file names.
- Keep file names aligned with the module name.
- Use a stable module prefix across files, functions, macros, and types.

## Source and Header Files

Use:

```text
uart_driver.c
uart_driver.h
uart_driver_internal.h
uart_driver_port.c
uart_driver_config.h
test_uart_driver.c
```

Avoid:

```text
UartDriver.c
uart-driver.c
uart driver.c
UART.c
driver.c
common.c
```

## File Role Suffixes

- `_internal.h`: private declarations for one module.
- `_config.h`: compile-time configuration for one module.
- `_port.c`: platform adaptation or OS/HAL binding.
- `_test.c` or `test_*.c`: tests, following the repository convention.
- `_mock.c`: test double implementation.

## Header Guard Naming

Use uppercase with underscores and a trailing `_H`:

```c
#ifndef UART_DRIVER_H
#define UART_DRIVER_H

#endif /* UART_DRIVER_H */
```

For public headers under paths, include path components when collision is likely:

```c
#ifndef DRIVERS_UART_UART_DRIVER_H
#define DRIVERS_UART_UART_DRIVER_H
```

If the repository consistently uses `#pragma once`, follow the repository. Otherwise prefer guards because they are portable and explicit.

## One File, One Main Responsibility

- A file should represent one module, one driver, one adapter, or one cohesive group of operations.
- Do not create `utils.c` or `common.c` unless it contains genuinely generic and stable utilities.
- Split files when unrelated responsibilities accumulate.
- Do not split files merely to make every function tiny; preserve navigability.

## Generated Files

- Mark generated files at the top.
- Keep generated names predictable.
- Do not mix generated and handwritten content in the same file unless the generator reserves explicit user sections.
