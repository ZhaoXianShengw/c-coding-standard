# Project Layout

## Recommended Tree

Use this structure when creating a new C project or reorganizing a project that has no stronger local convention:

```text
project/
|-- include/          public headers exported to other components
|-- src/              ordinary implementation files
|-- app/              application orchestration and product behavior
|-- modules/          cohesive reusable business or platform modules
|-- drivers/          device and peripheral drivers
|-- hal/              hardware abstraction layer
|-- bsp/              board support package
|-- middleware/       protocol stacks, RTOS adapters, filesystems
|-- tests/            unit and integration tests
|-- tools/            build, generation, and verification tools
`-- docs/             design notes and interface documentation
```

For Linux kernel modules, follow the kernel subsystem tree and local `Kconfig`/`Makefile` conventions instead of imposing this tree.

## Layering

Keep dependencies flowing in one direction:

- `app` may depend on `modules`, `middleware`, `hal`, `bsp`, and `drivers`.
- `modules` may depend on stable lower-level interfaces, not on `app`.
- `hal` may depend on `bsp` and low-level drivers.
- `drivers` must not depend on application code.
- `bsp` owns board-specific wiring and pin/resource mapping.

Do not let lower layers include application headers.

## Module Directory

For a non-trivial module, prefer:

```text
modules/uart/
|-- uart.c
|-- uart.h
|-- uart_internal.h
|-- uart_port.c
`-- test_uart.c
```

If the project uses global `include/`, put public headers there and keep private headers next to implementation files:

```text
include/uart.h
src/uart.c
src/uart_internal.h
```

## Public vs Private

- Public headers describe stable API and public types.
- Private headers share declarations only within one module.
- Do not include private headers from another module.
- Do not expose struct internals unless callers must allocate or inspect the object.
- Prefer opaque handles when the module owns state and invariants.

## Build Files

- Keep build metadata near the code it builds when the build system supports it.
- Avoid one huge build file with unrelated source lists.
- Keep generated files in a known generated directory or mark them clearly.
- Do not hand-edit generated files unless the repository requires it.

## Tests

- Put tests close enough to the module to make ownership obvious.
- Name tests after the unit under test: `test_uart.c`, `test_parse_frame.c`.
- Cover error paths, truncation paths, null argument handling, and boundary sizes.
