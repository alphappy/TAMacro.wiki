It is possible to alter the behavior of a macro with certain options.

## Overview
After a macro is declared with `/NAME:`, any following lines that also start with `/` set macro options.
An example of a macro option specification is `/PLAYER_INTERFERENCE: overwrite`.

All macro options are optional.
For that reason, every option has an explicitly-defined default.

Macro options may also be set on a per-cookbook (rather than per-macro) basis
by preceding them with `//` before any macros are declared.
This has the same effect as specifying the option for each macro individually.

## `PLAYER_INTERFERENCE`
_New in v0.8.7.2._
If the player's input is not neutral while a macro is running,
the value of `PLAYER_INTERFERENCE` determines what happens:
- `block`:  _Default._  Macro continues to run and player input is completely ignored.
- `overwrite`:  Macro continues to run but is overwritten by player input.
- `pause`:  Macro is suspended.
- `kill`:  Macro is terminated.

Note that pressing `MAP` is considered a non-neutral input, even in Arena.