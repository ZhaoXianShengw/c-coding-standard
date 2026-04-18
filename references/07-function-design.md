# Function Design

## Responsibility

Each function must do one thing. A function may contain several steps only when those steps all serve the same operation.

Split a function when:

- It mixes validation, parsing, I/O, policy, and formatting in one block.
- It has multiple unrelated exit reasons.
- It has deeply nested conditionals.
- It repeats a risky operation.
- A named helper would express a real concept.

Do not split a function when the helper would be a meaningless one-line pass-through.

## Length

Keep functions under 200 lines. Treat this as a hard limit unless modifying legacy code where a narrow surgical change is safer than a broad split.

Prefer shorter functions, but do not optimize for line count alone. A 90-line direct state machine can be clearer than ten tiny wrappers.

## Call Shape

Honor the project preference:

- A function should call as few other functions as practical while staying readable.
- A helper should be useful enough to be called by multiple functions or to isolate a complex/risky operation.
- Avoid deep call chains where each layer adds little meaning.
- Avoid large functions that duplicate the same logic because helpers were forbidden.

## Parameters

- Keep parameter count small.
- Use a `config_t` or request structure when parameters form one concept.
- Put the primary object first: `uart_read(uart, ...)`.
- Put source before destination only when local convention says so; for copy-like APIs follow the API's established order.
- Include explicit size parameters for arrays and buffers.
- Use `const` for input pointers.

## Return Values

- Return `0` for success and negative error codes when following Linux style.
- Return positive lengths/counts only when the API is explicitly a read/format operation and errors remain distinguishable.
- Do not ignore return values from allocation, copy, parse, lock, I/O, or registration calls.
- Use output parameters for multiple outputs.

## Control Flow

- Validate inputs early.
- Keep the normal path readable.
- Use `goto` cleanup for multi-resource error paths when it is clearer and safer.
- Avoid deeply nested `if` blocks.
- Avoid hidden side effects in conditions.

## Example Shape

```c
int uart_read(uart_t *uart, uint8_t *rx_buffer, size_t buf_size,
	      size_t *out_len)
{
	int ret;

	if (!uart || !rx_buffer || !out_len)
		return -EINVAL;

	if (!buf_size)
		return -EINVAL;

	ret = uart_check_ready(uart);
	if (ret)
		return ret;

	return uart_copy_rx(uart, rx_buffer, buf_size, out_len);
}
```

## Side Effects

Make side effects obvious from the function name. A `get_` function should not allocate, reset hardware, clear status, or consume data. Use `read_`, `take_`, `clear_`, or `consume_` when state changes.
