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
The body consists of any number of valid *inputs*, *commands*, and *comments*.

All lines are case-sensitive.
Leading and trailing spaces are ignored, meaning that indentation has no impact on the function of a macro
(though it will change its appearance on the display panel).

## Inputs
An input line instructs TAMacro to simulate a player input.
Each input line looks like <code>*INPUTS*~*duration*</code>.
- <code>*INPUTS*</code> is any combination of the letters `LRUDdFBJGT`.
  - `L`, `R`, `U`, and `D` indicate digital directional inputs.  Each also sends an analog input at 100%.
  - `J`, `G`, `T` indicate the `JUMP`, `GRAB`, and `THROW` inputs, respectively.  Each is strictly boolean.
  - `d` indicates a [fastroll](https://steamcommunity.com/sharedfiles/filedetails/?id=2954863557) input - analog down at 6% but not digital down.
  - `F` and `B` indicate `forward` and `backward` relative to the horizontal direction Slugcat was facing when the macro started executing.
- <code>*duration*</code> is the number of ticks to hold the input.  If omitted, the input is held for 1 tick.

An example of an input line is `LDJ~3` (which starts a slide if standing).
To indicate a neutral input, omit <code>*INPUTS*</code>; for example, `~1` is a single tick of neutral input.
If the input is not neutral, then <code>~*duration*</code> can be omitted to indicate a 1-tick input (e.g., `LDJ`).
The separator tilde (`~`) may also be replaced with a backtick (<code>\`</code>) or dash (`-`).

When an input line is executed, no other lines are executed until the next tick.

### Button presses
The state of `JUMP`, `GRAB`, and `THROW` on a given tick is a boolean; each is either pressed or not pressed on that tick.
There is no distinction between an input that was just pressed this tick and an input that was held from a previous tick.
Rain World decides whether a button was just pressed by comparing the current tick to the previous tick.
As such, it is not possible to "press" any button more than once per 2 ticks (20 times per second).

### Simultaneous opposing cardinal directions (SOCD)
If both `LEFT` and `RIGHT` are sent to Rain World at the same time, the `Player` object receives an input package with `x=0`.
This means that there is no distinction between both inputs being pressed and neither input being pressed.
Rain World is therefore an *SOCD-neutral* game.
This is as opposed to a *SOCD-last priority* game, which receives whichever of the two inputs was pressed later as long as both are held.

Specialized software or hardware can add a layer that intercepts player input and behaves as as an *SOCD scrubber*.
This makes it possible to effectively override the SOCD rule that a game follows internally.
With an SOCD scrubber set to last priority, pressing both `LEFT` and `RIGHT` will send only the later input of the two to Rain World,
as if the earlier input is not held at all.

Because SOCD scrubbers are a layer between a player's input and a target application, they have no effect on TAMacro,
whose inputs originate from the application itself.

## Comments
A macro may contain comments prefixed by `#`.
`#` must be the first character; comments cannot be affixed to the end of other lines.
Comment lines have no impact on the macro's functionality,
though they appear on the in-game display panel.

## Commands
A [[command]] instructs TAMacro to do something other than simulate a player input.
Most commands act as flow control, altering the order that macro instructions are executed in.
Some commands are classified instead as [[cheats|cheat]].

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
    >goto 1 unless scug located above 10
    >goto 1 unless scug located below 11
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
    >goto 1 unless scug located above 10
    >goto 1 unless scug located below 11
    J

Because this loop contains no input lines, it never sends an input to the game.
If unchecked, this would cause Rain World to freeze.

<s>By default, a macro can only run 100 [[primitive instructions|primitive instruction]] without sending an input to the game.
After the 100th primitive instruction, the macro is automatically terminated to avoid freezing Rain World.</s>
⚠ **<u>As of v0.8.3.29, a bug causes this crash prevention to fail.</u>** The Rain World application freezes upon executing an infinite instruction loop.