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

## Infinite loops
It is possible to create two types of infinite loops in TAMacro.

### Infinite input loop
If a macro prevents exiting (by having a logical loop)
but does not prevent ticking (by having inputs in that logical loop),
it runs an *infinite input loop*.
The following is an example of an infinite input loop:

    /NAME: infinite input loop
    >label 1
    R
    >goto 1 unless scug above 10
    >goto 1 unless scug below 11
    J

The two `goto` commands cover every possible circumstance, so the macro never reaches the `J` line.
It repeatedly sends the `R` input until interrupted.

Infinite input loops can be broken by pressing the interrupt key (`F2` by default).

### Infinite instruction loop
If a macro prevents exiting *and* ticking (by having no inputs in a logical loop),
it runs an *infinite instruction loop*.
The following is an example of an infinite instruction loop:

    /NAME: infinite instruction loop
    >label 1
    >goto 1 unless scug above 10
    >goto 1 unless scug below 11
    J

Because this loop contains no input lines, it never sends an input to the game.
If unchecked, this would cause Rain World to freeze.

By default, a macro can only run 100 [[primitive instruction]] without sending an input to the game.
After the 100th primitive instruction, the macro is automatically terminated to avoid freezing Rain World.