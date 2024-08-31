**Conditions** are tested by the `goto` [[command]] for code flow control.
For instance, `>goto 1 if scug touch wall` jumps to label `1` only if Slugcat touches a wall.

## `scug animation`
*Upcoming feature.*
This condition is true if Slugcat is currently in the given animation.
This checks `Player.animation.value`.

A `scug animation` condition looks like <code>scug animation *value*</code>.
- <code>*value*</code> must be the `value` of an `AnimationIndex`. It may be one of the following (case-sensitive):
  - `None`, `CrawlTurn`, `StandUp`, `DownOnFours`, `LedgeCrawl`, `LedgeGrab`, `HangFromBeam`, `GetUpOnBeam`, `StandOnBeam`, `ClimbOnBeam`, `GetUpToBeamTip`, `HangUnderVerticalBeam`, `BeamTip`, `CorridorTurn`, `SurfaceSwim`, `DeepSwim`, `Roll`, `Flip`, `RocketJump`, `BellySlide`, `AntlerClimb`, `GrapplingSwing`, `ZeroGSwim`, `ZeroGPoleGrab`, `VineGrab`, `Dead`.

## `scug hold`
This condition is true if Slugcat is holding an object of the given type in a particular hand.
This checks `Player.grasps`.

A `scug hold` condition looks like <code>scug hold *type* in *hand*</code>.
- <code>*type*</code> must be one of the following:
  - `ANY`, which checks for any object.
  - `WEAPON`, which checks for any [weapon](https://rainworld.miraheze.org/wiki/Technical_Glossary/Classification#Weapons).
  - The `value` of an `AbstractObjectType`, such as `Rock` or `DangleFruit`.
- <code>*hand*</code> must be one of the following:
  - `first`, which checks Slugcat's right hand (player's left).  If both hands are full, the item in the `first` hand is thrown when `THROW` is input.
  - `second`, which checks Slugcat's left hand (player's right).

## `scug located`
This condition is true if Slugcat's position is beyond a certain threshold in the given direction.
This checks `Player.DangerPos`.

A `scug located` condition looks like <code>scug located *direction* *threshold*</code>.
- <code>*direction*</code> must be `left of`, `right of`, `below`, or `above`.
- <code>*threshold*</code> must be a decimal number representing a position relative to the room's origin in units (not tiles).  The origin is usually near the bottom-left corner of the room.

## `scug touch`
This condition is true if Slugcat is contacting certain geometry.
This checks `BodyChunk.ContactPoint`.

A `scug touch` condition looks like <code>scug touch *surface*</code>.
- <code>*surface*</code> must be one of the following:
  - `wall`, which checks against vertical geometry.
  - `floor`, which checks against horizontal geometry below.
  - `ceiling`, which checks against horizontal geometry above.

## `scug want`
This condition is true is Slugcat "wants" to pick up an item.
This checks `Player.pickupCandidate`, which is usually ([but not always](https://rainworld.miraheze.org/wiki/Slugcat/Grabability#Grabability)) the closest grabable item.

A `scug want` condition looks like <code>scug want *type*</code>.
- <code>*type*</code> has the same meaning as in `scug hold`.