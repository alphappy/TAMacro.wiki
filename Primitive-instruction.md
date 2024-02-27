*Page under construction!*

**Primitive instructions** or **PIs** are the underlying building blocks of [[macros|macro]].
Each line of a macro, whether an input or a [[command]], is effectively converted to some number of PIs.

Unless you are planning to write your own commands or parsers, you do not need to understand PIs.

## Overview
The PI system is modeled after [CIL](https://en.wikipedia.org/wiki/Common_Intermediate_Language).
Each PI has a type and some `object` as an operand.