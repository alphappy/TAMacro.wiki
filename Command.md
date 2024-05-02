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
- <code>*macro*</code> is the absolute path and name of a macro.  The name is case-sensitive.

`>execute foo/bar/baz` would execute the macro named `baz` from the cookbook at `ModConfigs/TAMacro/foo/bar.tmc`.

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