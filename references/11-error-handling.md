# Error Handling

## Return Convention

Follow Linux style unless the repository has a stronger convention:

- Return `0` on success.
- Return negative error codes on failure.
- Return positive counts only for APIs whose primary result is a count.

Kernel code should use kernel error codes such as `-EINVAL`, `-ENOMEM`, `-EIO`, `-ETIMEDOUT`.

Portable C can use project-defined negative error codes:

```c
typedef enum app_error {
	APP_ERR_OK = 0,
	APP_ERR_INVALID = -1,
	APP_ERR_NOMEM = -2,
	APP_ERR_TIMEOUT = -3,
} app_error_e;
```

## Validation

Validate parameters at API boundaries:

- Null pointers.
- Buffer capacity.
- Length consistency.
- Enum range.
- Alignment or hardware constraints.
- State machine preconditions.

Do not over-check every private helper if the caller already enforces invariants and the helper is not exposed.

## Cleanup

Use a single cleanup path when multiple resources can be acquired:

```c
int init_device(device_t *dev)
{
	int ret;

	ret = alloc_buffer(dev);
	if (ret)
		return ret;

	ret = request_irq(dev);
	if (ret)
		goto free_buffer;

	return 0;

free_buffer:
	free_buffer(dev);
	return ret;
}
```

Use labels named after the action they perform, not the failure that reached them.

## Error Propagation

- Preserve specific errors when the caller can act on them.
- Add context through logs where appropriate, not by replacing every error with `-EIO`.
- Do not log and return at every layer unless the project wants noisy logs.
- Avoid swallowing errors from cleanup if they matter.

## Defensive Defaults

- Initialize output parameters only after validation, or set them to safe defaults at function entry.
- On failure, leave objects in their previous valid state or a documented safe state.
- Make partial initialization reversible.

## Assertions

Use assertions for impossible internal invariants, not user input.

In kernel code, avoid crashing for recoverable input. Use `WARN_ON_ONCE` carefully and only when continuing is safe and the condition indicates a bug.

## Truncation

For formatting and string copy:

- Define whether truncation is allowed.
- Return an error or required length if truncation loses meaning.
- Always guarantee termination for C strings.
