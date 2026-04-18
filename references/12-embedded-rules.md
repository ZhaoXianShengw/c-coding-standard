# Embedded and Linux-Adjacent Rules

## Hardware Registers

- Use fixed-width integer types for registers.
- Use `volatile` or kernel MMIO accessors as required by the platform.
- Do not access MMIO through ordinary cached pointers.
- Use read/write helpers when the platform provides them.
- Document required ordering, delays, and reset sequences.

Linux kernel code should prefer appropriate accessors such as `readl`, `writel`, `ioread32`, and `iowrite32` according to subsystem convention.

## Interrupt Context

In ISR or hard interrupt context:

- Do not sleep.
- Do not call blocking APIs.
- Do not allocate with sleepable flags.
- Do not perform long formatting or heavy logging.
- Acknowledge hardware promptly.
- Defer work to a tasklet, workqueue, thread, or RTOS task when needed.

## Concurrency

- Document which contexts can call each API.
- Protect shared state with the correct primitive.
- Keep lock ordering explicit.
- Do not call unknown callbacks while holding a lock unless documented.
- Avoid holding locks during I/O that can block.

## Time and Units

Names must include units:

```c
uint32_t timeout_ms;
uint32_t pulse_width_us;
```

Avoid raw delay loops unless the platform requires them and they are calibrated.

## Endianness

- Do not cast byte buffers to structs for wire data.
- Read and write multi-byte fields explicitly or with endian helpers.
- Use fixed-width types for protocol fields.
- Avoid assuming host endianness.

## Alignment and Packing

- Avoid packed structs unless required by ABI or hardware.
- Never assume unaligned access is safe.
- Copy from packed or wire data into aligned local variables before arithmetic where needed.
- Document any ABI-visible struct layout.

## Resource Lifecycle

For drivers:

- Request resources in probe/init.
- Release resources in reverse order.
- Make remove/deinit safe after partial init failure.
- Keep hardware disabled after failed initialization.
- Avoid registering public interfaces before the object is fully initialized.

## Configuration

- Keep board configuration in BSP/device tree/platform data, not scattered in drivers.
- Keep product policy out of low-level drivers.
- Use compile-time options only for real build variants.
