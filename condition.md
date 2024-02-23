**Conditions** are tested by the `goto` [[command]] for code flow control.
For instance, `>goto 1 if scug touch wall` jumps to label `1` only if Slugcat touches a wall.

## <code>scug hold *type* in *hand*</code>
This condition is true if Slugcat is holding an object of the given type in a particular hand.

- <code>*type*</code> must be one of the following:
  - `ANY`, which checks for any object.
  - `WEAPON`, which checks for any [weapon](https://rainworld.miraheze.org/wiki/Technical_Glossary/Classification#Weapons).
  - The `value` of an `AbstractObjectType`, such as `Rock` or `DangleFruit`.
- <code>*hand*</code> must be one of the following:
  - `first`, which checks in Slugcat's right hand (player's left).  If both hands are full, the item in the `first` hand is thrown when `THROW` is input.
  - `second`, which checks in Slugcat's left hand (player's right).

## <code>scug located *direction* *threshold*</code>
This condition is true if Slugcat's position is beyond a certain threshold in the given direction.
This checks `Player.DangerPos`.

- <code>*direction*</code> must be `left of`, `right of`, `below`, or `above`.
- <code>*threshold*</code> must be a decimal number representing a position relative to the room's origin in tiles.  The origin is usually near the bottom-left corner of the room.

## <code>scug touch *surface*</code>
This condition is true if Slugcat is contacting certain geometry.
This checks `BodyChunk.ContactPoint`.

- <code>*surface*</code> must be one of the following:
  - `wall`, which checks against vertical geometry.
  - `floor`, which checks against horizontal geometry below.
  - `ceiling`, which checks against horizontal geometry above.

## <code>scug want *type*</code>
This condition is true is Slugcat "wants" to pick up an item.
This checks `Player.pickupCandidate`, which is usually ([but not always](https://rainworld.miraheze.org/wiki/Slugcat/Grabability#Grabability)) the closest grabable item.

- <code>*type*</code> has the same meaning as in `scug hold`.