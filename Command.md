TAMacro supports a limited set of **commands**, which are any lines in a macro that are not inputs.

Commands are always prefixed with `>`.

## <code>>goto *name* *if|unless* *condition*</code>
The `goto` command tests some condition and then potentially jumps to a previously set label.

- <code>*name*</code> must be the name of a label set somewhere in the same macro.
- <code>*if|unless*</code> must be either `if` or `unless`.  The former will only jump if the condition is true, and the latter only if it is false.
- <code>*condition*</code> must be a valid [[condition]] to test.

## <code>>label *name*</code>
The `label` command sets a label (a marker or checkpoint) that a <code>goto</code> command can jump to later.

- <code>*name*</code> must be an alphanumeric string without spaces that names the label. Label names are case-sensitive and must be unique.