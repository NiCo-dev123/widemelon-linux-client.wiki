# Analog stick calibration

The Trimui Smart Pro S may report asymmetric left-stick values: a direction can reach a smaller range than another even after calibration.

WideMelon Client provides four directional multipliers to compensate for this issue:

- Top
- Bottom
- Left
- Right

They are available from `Settings > Input mapping > Left stick calibration`.

> [!IMPORTANT]
> These multipliers do not replace system stick calibration. Calibrate the stick in the operating system first, then use the multipliers only to correct any remaining asymmetric range.

The correction is stored locally in `tsps-stick.conf`. It is specific to the console and is not part of input presets.
