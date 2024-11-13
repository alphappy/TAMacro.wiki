TAMacro supports a limited set of **cheats** primarily intended for quickly setting initial conditions for a macro.

Cheats are always prefixed with `!`.

## `get`
*New in v0.7.3.*
Spontaneously get an item.

`get` creates an item out of thin air.
Slugcat automatically grabs it as if `GRAB` was pressed
(i.e., it goes to their right hand before the left hand if possible, and otherwise just drops to the floor),
although it does not actually send a `GRAB` input,
nor does it tick.

Not all item types have been tested with `get`.

A `get` command looks like <code>!get *item*</code>.
* <code>*item*</code> is the case-sensitive `value` of an `AbstractObjectType` (such as `Rock` or `Spear`).
  * `ExplosiveSpear` is handled specially.

## `scugstate`
*New in v0.9.0.*
Set Slugcat's physical state variables.

`scugstate` instantly sets most of Slugcat's state variables.
This includes things like `jumpBoost`, `ledgeGrabCounter`, `slowMovementStun`, and `canJump`.

Importantly, `scugstate` does not directly save any reference-type fields (except those which inherit `ExtEnum`).
This means it does not set such things as `grasps`, `room`, `objectInStomach`, or `redsIllness`.

`scugstate` commands are generated automatically when recording a macro.
This may disabled in the Remix settings.

A `scugstate` command looks like <code>!scugstate *fullstate*</code>.
- <code>*fullstate*</code> is a `;`-separated list of every supported state variable following a version specification such as `1_`.

`scugstate` sets all fields of the `Player self`, `self.bodyChunks[0]`, `self.bodyChunks[1]`, and `self.bodyChunkConnections[0]` that have any of the following types: `bool`, `int`, `float`, `float[]`, `string`, `Vector2`, `Vector2?`, `IntVector2`, `IntVector2?`, `Player.InputPackage`, `Player.InputPackage[]`, `Player.AnimationIndex`, `Player.BodyModeIndex`, `PhysicalObject.BodyChunkConnection.Type`.
`scugstate` does not set properties, though it does set property backing fields.

## `state`
*New in v0.9.5.*
Set a single part (field) of Slugcat's state.

A `state` command looks like <code>!state *object* *field* *value*</code>.
- <code>*object*</code> is the object to be acted upon.
It must be one of `player`, `bc0`, `bc1`, or `bcc`,
for `Player`, `Player.bodyChunks[0]`, `Player.bodyChunks[1]`, and `Player.bodyChunkConnections[0]`, respectively.
- <code>*field*</code> is the name of the field to be changed.  The name must be exact.
- <code>*value*</code> is a string representation of the value to set the field to.
The format this must follow depends on the type of the targeted field.
  - For `bool` fields, it must be either `true` or `false`.
  - For `int` fields, it must be a 32-bit signed integer (e.g., `123`).
  - For `float` fields, it must be a `float.Parse`able representation of a 32-bit float (e.g., `-22.222`).
  - For `string` fields, <code>*value*</code> is used literally.
  - For `Vector2`, `Vector2?`, `IntVector2`, and `IntVector2?` fields, the components must be separated by a pipe `|` (e.g., `1.2|1.2`).
  - For `InputPackage` fields, it must look like `x|y|jmp|thrw|pckp|mp|gamePad|crouchToggle|analogueDir|downDiagonal`.
`x`, `y`, and `downDiagonal` are `int`s, `analogueDir` is a `float[2]`, and everything else is a `bool`
(e.g., `-1|0|true|false|false|false|false|false|-0.9,0|false`).
  - For `AnimationIndex`, `BodyModeIndex`, and `BodyChunkConnection.Type` fields,
it must be the `value` to use as a string (e.g., `Roll`, `Default`, or `Normal`).
  - For array fields, such as `float[]`, the elements must be separated by a comma `,` (e.g., `1.2,1.2`).

This encompasses all fields which `!scugstate` serializes.  No other field is supported.

If any value should be set to `null`, it must be written `<NULL>`.

## `warp`
*New in v0.7.2.*
Warp Slugcat to a specified position.

`warp` runs an infinite input loop until the warp completes.
The input sent each tick is whatever input immediately precedes the warp; if `!warp` is the very first command, that input is neutral.
This input is sent at least once, even when warping within the same room.

The moment after the warp completes, Slugcat's position is `SuperHardSet`, which places both body chunks in the same location.
It may be desirable to allow for some time (20 ticks or more) for the chunks to separate and reach an equilibrium.

Warping does not affect other parts of Slugcat's state, such as velocity, animation, or body mode.

A `warp` command looks like <code>!warp *room* *x* *y*</code> or <code>!warp *x* *y*</code>.
- <code>*room*</code> is the case-sensitive name of the room to warp to.  If specified, [Warp Menu](https://steamcommunity.com/sharedfiles/filedetails/?id=2920446893) must be enabled.  If unspecified, Slugcat is warped to the current room.
  - ⚠ If the room is invalid, the simulation freezes.  Pausing and warping manually unfreezes the simulation.
- <code>*x*</code> and <code>*y*</code> are the coordinates to warp to (specifically, the point to <code>SuperHardSetPosition</code> to).

`!warp 200 300` would warp Slugcat to 200 units right and 300 units above (10 tiles right and 15 tiles above) the current room's origin.