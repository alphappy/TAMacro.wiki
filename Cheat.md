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