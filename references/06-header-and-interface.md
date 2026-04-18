# Headers and Interfaces

## Header Self-Containment

Every public header must compile when included alone. A `.c` file should include its own header first:

```c
#include "uart.h"

#include <linux/errno.h>
#include <linux/slab.h>
```

For portable C:

```c
#include "uart.h"

#include <errno.h>
#include <stddef.h>
#include <stdint.h>
```

## Include Minimality

- Include only what the header needs.
- Use forward declarations when a pointer to an incomplete type is enough.
- Do not include private headers in public headers.
- Do not use catch-all headers to avoid thinking about dependencies.

## Public Header Contents

Public headers may contain:

- Public typedefs.
- Public enum constants.
- Public configuration structures.
- Opaque type declarations.
- Function declarations.
- Compile-time constants.
- Small `static inline` helpers only when they are performance-critical or type-safe wrappers.

Public headers must not contain:

- Writable object definitions.
- Private state fields unless intentionally public.
- Large implementation logic.
- Unrelated includes.

## API Comment Requirements

For public or cross-module APIs, document:

- Purpose.
- Parameter direction and ownership.
- Buffer length and units.
- Whether pointer parameters may be `NULL`.
- Return value and error codes.
- Context restrictions: sleepable, IRQ-safe, thread-safe, lock expectations.
- Truncation behavior for string or buffer functions.

Keep comments concise. Do not restate the function name.

## Header Guards

Use header guards unless the repository standard requires `#pragma once`.

```c
#ifndef UART_H
#define UART_H

#endif /* UART_H */
```

## Exported Symbols

- Give exported functions a module prefix.
- Avoid exporting helpers that are only used by one `.c` file.
- Keep ABI-visible structures stable.
- Do not rename exported symbols without checking callers.

## Include Order

Follow local convention. When no convention exists:

1. Own header.
2. C standard or kernel headers.
3. External library headers.
4. Project public headers.
5. Project private headers.

Separate groups with blank lines.
