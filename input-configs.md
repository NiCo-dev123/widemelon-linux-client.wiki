> [!NOTE]
> This section of the code is still under development.
> The documentation is still work in progress and might not reflect 100% of the actual code.

```json
{
  "name": "Default",
  "left_stick_mode": "D-pad",
  "right_stick_mode": "Disabled",
  "left_cursor_speed_limit": 350,
  "right_cursor_speed_limit": 350,
  "map_a_output": "key-press",
  "map_a_button": "A",
  "map_b_output": "key-press",
  "map_b_button": "B",
  "map_x_output": "key-press",
  "map_x_button": "X",
  "map_y_output": "key-press",
  "map_y_button": "Y",
  "map_l_output": "key-press",
  "map_l_button": "L",
  "map_r_output": "key-press",
  "map_r_button": "R",
  "map_l2_output": "disabled",
  "map_l2_button": "disabled",
  "map_r2_output": "stylus-press",
  "map_r2_button": "disabled",
  "map_dpad_left_output": "key-press",
  "map_dpad_left_button": "D-pad left",
  "map_dpad_right_output": "key-press",
  "map_dpad_right_button": "D-pad right",
  "map_dpad_up_output": "key-press",
  "map_dpad_up_button": "D-pad up",
  "map_dpad_down_output": "key-press",
  "map_dpad_down_button": "D-pad down",
  "map_select_output": "key-press",
  "map_select_button": "Select",
  "map_start_output": "key-press",
  "map_start_button": "Start",
  "map_l3_output": "disabled",
  "map_l3_button": "disabled",
  "map_r3_output": "disabled",
  "map_r3_button": "disabled"
}
```

| parameter            | Role             | Values                                                                | Description                                |
| -------------------- | ---------------- | --------------------------------------------------------------------- | ------------------------------------------ |
| name                 | config name      | any String                                                            |                                            |
| left_stick_mode      | left stick mode  | `Analog Centered`, `Cursor`, `Disabled`, `D-pad`,                     | see [Analog stick modes](./key-mapping.md) |
| right_stick_mode     | right stick mode | Same as above                                                         | Same as above                              |
| map\_{input}\_output | output type      | `key-press`, `key-hold`, `stylus-press` `stylus-hold`, `screen-press` | see [Output types](./key-mapping.md)       |
