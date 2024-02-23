A **cookbook** is a file containing [[macros|macro]].
Cookbooks have the extension `.tmc`.

## Syntax
### Cookbook metadata
The first lines of a cookbook must be *cookbook metadata*.
Each line of this metadata looks like <code>//*PROPERTY*: *value*</code>.

Right now, the only meaningful (and required) cookbook metadata is the parser version (`PARSER`), and it can only have the value `1`.
This would be specified by `//PARSER: 1`.

### Macros
Following the metadata are the definitions of any number of [[macros|macro]].