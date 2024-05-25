TAMacro supports a limited set of **commands** which change the order in which inputs are processed.

Flow control commands are always prefixed with `>` (in contrast to [[cheat]] commands).

## `execute`
*New in v0.5.0.*
Immediately begin executing another macro.

The currently running macro (the *caller*) pauses while the new macro (the *callee*) runs.
The state of the caller is preserved and suspended until the callee finishes.

`execute` does not cause a tick; the callee must still tick to send input.

Executing a macro that has already been called without finishing will *not* preserve its state;
that is, macros are static and do not have multiple instances.

An `execute` command looks like <code>>execute *macro*</code>.
- <code>*macro*</code> is the name of another macro, including path.  The name is case-sensitive.  Starting with v0.8.5, this path must be Unix-style and may be a relative path.

### Examples
- Prior to v0.8.5, `>execute foo/bar/baz` would execute the macro named `baz` from the cookbook at `ModConfigs/TAMacro/foo/bar.tmc`.
- Starting with v0.8.5, when run from a macro in `ModConfigs/TAMacro/pebbles/SU/main.tmc`:
  - `>execute start` would execute the macro named `start` in `ModConfigs/TAMacro/pebbles/SU/main.tmc`.
  - `>execute ../A25/itemless` would execute the macro named `itemless` in `ModConfigs/TAMacro/pebbles/SU/A25.tmc`.
  - `>execute ../../HI/main/start` would execute the macro named `start` in `ModConfigs/TAMacro/pebbles/HI/main.tmc`.

## `goto`
The `goto` command tests some condition and then potentially jumps to a label.

A `goto` command looks like <code>>goto *name* *if|unless* *condition*</code>.
- <code>*name*</code> must be the name of a label set somewhere in the same macro.
- <code>*if|unless*</code> must be either `if` or `unless`.  The former will only jump if the condition is true, and the latter only if it is false.
- <code>*condition*</code> must be a valid [[condition]] to test.

`>goto 2 unless scug touch floor` would go to the label named `2` unless Slugcat is touching the floor at the time.

## `label`
The `label` command indicates a label (a marker or checkpoint) that a <code>goto</code> command can jump to later.

Labels are parsed when a macro is being read for the first time.
When a macro is running, the `label` command does nothing.

A `label` command looks like <code>>label *name*</code>.
- <code>*name*</code> must be an alphanumeric string without spaces that names the label. Label names are case-sensitive and must be unique.

`>label 2` would set a label with the name `2`.

## `refpoint`
_New in v0.9.2._
Set Slugcat's current position as the reference point for measuring maximum displacement during macro execution.

The position used is the center of Slugcat's lower chunk.
The maximum absolute displacement in `x` and `y` are tracked separately and displayed on the control panel in units.

Displacement ceases to be updated once the macro is finished executing;
if there is some freefall time at the end of the macro that should be measured,
add neutral inputs to the end of the macro (perhaps repeated by a [[condition]] such as `unless scug touch floor`).

A `refpoint` command looks like `>refpoint`; it has no arguments.