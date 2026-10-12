> [!NOTE]
> This section of the code is still under development.
> The documentation is still work in progress and might not reflect 100% of the actual code.

`WideMelonDS` lets you use key mapping for two usages :

- Remap an input to a button press
- Remap an input to a stylus action

Different actions can count as inputs :

- Button presses (A, B, X, Y, D-PAD, L, R, L2, R2, L3, R3, SELECT, START)
- Analog stick movement

Inputs can be used to trigger different outputs :

- Button presses (A, B, X, Y, D-PAD, L, R, SELECT, START)
- Button toggles
- Stylus movement
- Stylus presses

By default, the Trimui Smart Pro S buttons are mapped to their equivalent on the DS.
The left analog stick is mapped to the D-pad. The right stick is disabled. L2 and R2 are disabled.

To create a custom preset, go to `Settings>Input configs>New`
Below is the complete list of parameters that can be edited.

# Analog stick modes

Both analog sticks can be mapped to different input-types in-game. This allows the player to add stick support to some games like Super Mario 64 DS or Metroid Prime Hunters for example.

> [!NOTE]
> These modifications of the stick behaviour are only effective during gameplay. It does not affect the app UI.

## Disabled

The analog stick is disabled.

## D-Pad

The analog stick will send D-pad inputs.

## Analog centered

The stylus can move in a circular area centered on the screen.

## Cursor

The stick will move the stylus freely around the screen area.

# Input types

## Physical buttons

Every button of the TrimUI Smart Pro S can be used as input, except `home`, `menu`, `fn`, `volume` and `power`.
Key combinations are not supported as input.

## Analog sticks dead-zones

Analog sticks use a separate input-output logic (see [Analog Stick Modes](#analog-stick-modes)).
However, it is possible to use the crossing of a dead-zone as an input type.
This is useful in games with a "run" button. The press of the button can be mapped to the analog stick using a threshold.

# Output types

## Key press

Press any key on the DS : A, B, X, Y, D-PAD, L, R, SELECT, START

## Key hold

Toggle a key press. It will automatically hold the key.

## Stylus Press

Press the stylus at the current location of the client cursor.

## Stylus Hold

Toggle a stylus press. It will automatically hold the stylus at the location of the client cursor.

## Screen press

Move the stylus to fixed X,Y coordinates on the screen and press the stylus.
This is very useful for games that use fixed UI elements on the bottom screen.

# Input configuration files

These files are stored on the SD card, in `.json` format.
For more information, see [Input Configs](./input-configs.md).
