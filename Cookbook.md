A **cookbook** is a file containing [[macros|macro]].

## Location
Cookbooks must have the extension `.tmc` and be placed in the mod configs folder for TAMacro to read them.
On a Windows 10 system, this is usually `%appdata%/../LocalLow/Videocult/Rain World/ModConfigs/TAMacro/`.
They may be placed in subfolders within this folder as well.
When TAMacro starts up, it will print the exact location of this folder to `consoleLog.txt`
(search for `[TAMacro]  Ensuring main cookbook ready:`).

## Syntax
### Cookbook metadata
The first lines of a cookbook must be *cookbook metadata*.
Each line of this metadata looks like <code>//*PROPERTY*: *value*</code>.

Right now, the only meaningful (and required) cookbook metadata is the parser version (`PARSER`), and it can only have the value `1`.
This would be specified by `//PARSER: 1`.

### Macros
Following the metadata are the definitions of any number of [[macros|macro]].