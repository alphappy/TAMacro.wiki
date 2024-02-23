A **macro** defines a set of instructions for TAMacro to follow to simulate player input.

The syntax for macros is covered here.
The syntax for the cookbook which contains the macros is covered [[on that page|cookbook]].

## Metadata
A macro must start with *metadata*.
Each line of metadata looks like <code>/*PROPERTY*: *value*</code> (note one slash instead of the two slashes for cookbook metadata).

Right now, the only required metadata is `NAME`.
Each macro must have unique name, and names are case-sensitive.

## Body
After the metadata is the *body* of the macro.
The body consists of any number of valid *inputs* and *commands*.

All lines are case-sensitive.
Leading and trailing spaces are ignored, meaning that indentation has no impact on the function of a macro
(though it will change its appearance on the display panel).

## Inputs
An input line instructs TAMacro to simulate a player input.
Each input line looks like <code>*INPUTS*</code> or <code>*INPUTS*~*duration*</code>.
- <code>*INPUTS*</code> is any combination of the letters `LRUDFBJGT`.  Except for `FB`, each correspond to the appropriate digital input.
  - Note that `R` overwrites `L` and `U` overwrites `D`.  The `Player` object cannot receive simultaneous opposing cardinal directions; such an input sent to the game results in both cancelling out.
  - `F` and `B` correspond to `forward` and `backward` relative to the horizontal direction Slugcat was facing when the macro started executing.
  - Omitting <code>*INPUTS*</code> sends a neutral input.
- <code>*duration*</code> is the number of ticks to hold the input.  If omitted, the input is held for 1 tick.
  - If <code>*INPUTS*</code> is omitted for a neutral input, <code>*duration*</code> must be specified.  A 1-tick neutral input looks like `~1`.

When an input line is executed, no other lines are executed until the next tick.

## Commands
A [[command]] instructs TAMacro to do something other than simulate a player input.