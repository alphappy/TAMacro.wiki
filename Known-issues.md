Following is a list of known issues with TAMacro v0.7.2.
If you find any issues not already documented, ping or DM me on Discord (@alphappy) or open a GitHub issue.

### Stability issues
- ⚠ <u>**Exiting Arena while the most recently run macro was one that got terminated for running too many instructions causes the game to freeze.**</u> Running a valid macro before exiting prevents the freeze.
- ⚠ <u>**Attempting to `!warp` to an invalid room freezes the simulation.**</u> Pausing and manually warping unfreezes the simulation.
- ⚠ <u>**Dying during macro execution sometimes makes the game not respond to `PAUSE` input.**</u>

### Performance issues
- ⚠ <u>**`!warp`ing to another room sometimes causes bellyglitch (where Slugcat's torso becomes invisible).**</u>
- Macros don't terminate when the simulation is restarted and will pick back up where they left off (fixed in v0.7.9).
- A macro being called by itself through `>execute` - even indirectly, as in `A` calling `B` calling `A` - will reset its own state; the two different calls to `A` do not invoke unique instances of `A`.

### Cosmetic issues
- The display panel text doesn't look great.
- The display panel resets when the simulation is restarted, even if macros are still loaded (partially fixed in v0.7.9).
- `DisplayPanel.Update()` frequently raises an `ArgumentOutOfRangeException`.  It doesn't seem to cause any actual issues, but it does generate an `exceptionLog.txt`.