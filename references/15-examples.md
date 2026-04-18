# Examples

## Naming

Good:

```c
#define SENSOR_MAX_RETRY 3

typedef enum sensor_state {
	SENSOR_STATE_IDLE,
	SENSOR_STATE_ACTIVE,
	SENSOR_STATE_FAULT,
} sensor_state_e;

typedef struct sensor_config {
	uint32_t sample_period_ms;
	uint16_t active_channel;
} sensor_config_t;

int init_sensor(const sensor_config_t *config);
int read_sensor(uint8_t *rx_buffer, size_t buf_size, size_t *out_len);
```

Bad:

```c
#define sensorMaxRetry 3
typedef enum sensor_state sensor_state_t;
int SensorRead(unsigned char *p, int n);
```

## Safer String Copy

Kernel-style:

```c
ret = strscpy(name_buf, src_name, sizeof(name_buf));
if (ret < 0)
	return ret;
```

Portable fallback:

```c
if (!dst_size)
	return -EINVAL;

snprintf(dst, dst_size, "%s", src);
if (strlen(src) >= dst_size)
	return -ENOSPC;
```

If forced to use `strncpy`:

```c
if (!dst_size)
	return -EINVAL;

strncpy(dst, src, dst_size - 1);
dst[dst_size - 1] = '\0';
```

## Global State Encapsulation

Avoid:

```c
int motor_state;
```

Prefer:

```c
static motor_state_e motor_active_state;

motor_state_e get_motor_state(void)
{
	return motor_active_state;
}
```

## Cleanup Path

```c
int start_device(device_t *device)
{
	int ret;

	if (!device)
		return -EINVAL;

	ret = alloc_device_buffer(device);
	if (ret)
		return ret;

	ret = enable_device_irq(device);
	if (ret)
		goto free_buffer;

	ret = enable_device_hw(device);
	if (ret)
		goto disable_irq;

	return 0;

disable_irq:
	disable_device_irq(device);
free_buffer:
	free_device_buffer(device);
	return ret;
}
```

## Opaque Module API

Header:

```c
typedef struct frame_parser frame_parser_t;

int create_parser(frame_parser_t **out_parser);
void destroy_parser(frame_parser_t *parser);
int parse_frame(frame_parser_t *parser, const uint8_t *rx_buffer,
		size_t rx_len, frame_t *out_frame);
```

Implementation owns `struct frame_parser`.

## Macro Replacement

Avoid:

```c
#define CHECK_RANGE(x, min, max) ((x) >= (min) && (x) <= (max))
```

Prefer:

```c
static inline bool check_range_u32(uint32_t value, uint32_t min_value,
				   uint32_t max_value)
{
	return value >= min_value && value <= max_value;
}
```

## Unit-Aware Names

Good:

```c
uint32_t timeout_ms;
uint32_t delay_us;
size_t payload_len;
size_t buf_size;
```

Bad:

```c
uint32_t timeout;
uint32_t delay;
int len;
```
