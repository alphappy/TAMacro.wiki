TAMacro supports a limited set of **commands**, which are any lines in a macro that are not inputs.

Commands are always prefixed with `>`.

## `goto`
The `goto` command tests some condition and then potentially jumps to a label.

A `goto` command looks like <code>>goto *name* *if|unless* *condition*</code>.
- <code>*name*</code> must be the name of a label set somewhere in the same macro.
- <code>*if|unless*</code> must be either `if` or `unless`.  The former will only jump if the condition is true, and the latter only if it is false.
- <code>*condition*</code> must be a valid [[condition]] to test.

## `label`
The `label` command indicates a label (a marker or checkpoint) that a <code>goto</code> command can jump to later.

Labels are parsed when a macro is being read for the first time.
When a macro is running, the `label` command does nothing.

A `label` command looks like <code>>label *name*</code>.
- <code>*name*</code> must be an alphanumeric string without spaces that names the label. Label names are case-sensitive and must be unique.