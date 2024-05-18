It is possible to alter the behavior of a macro with certain options.

## Overview
After a macro is declared with `/NAME:`, any following lines that also start with `/` set macro options.
An example of a macro option specification is `/PLAYER_INTERFERENCE: overwrite`.

All macro options are optional.
For that reason, every option has an explicitly-defined default.

Some macro options may also be set on a per-cookbook (rather than per-macro) basis
by preceding them with `//` before any macros are declared.
This has the same effect as specifying the option for each macro individually.

## `GLOBAL_HOTKEY`
_New in v0.9.1.0._
`GLOBAL_HOTKEY` specifies a global hotkey which should always trigger this macro, regardless of what folder is currently being viewed.
See [Unity's documentation](https://docs.unity3d.com/ScriptReference/KeyCode.html) for a list valid `KeyCodes`.
Default `None`, which means no hotkey triggers the macro globally.

The hotkey must not already be bound by TAMacro, including other macros.
However, no check is made for collision with Rain World's own binds or those of other mods.

`GLOBAL_HOTKEY` cannot be set on a per-cookbook basis.

## `PLAYER_INTERFERENCE`
_New in v0.8.7.2._
If the player's input is not neutral while a macro is running,
the value of `PLAYER_INTERFERENCE` determines what happens:
- `block`:  _Default._  Macro continues to run and player input is completely ignored.
- `overwrite`:  Macro continues to run but is overwritten by player input.
- `pause`:  Macro is suspended.
- `kill`:  Macro is terminated (equivalent to the normal interrupt keybind - `F2` by default).

Note that pressing `MAP` is considered a non-neutral input, even in Arena.