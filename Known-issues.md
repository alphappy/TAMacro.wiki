Following is a list of known issues with TAMacro v0.8.3.
If you find any issues not already documented, ping or DM me on Discord (@alphappy) or open a GitHub issue.

### Stability issues
- ⚠ <u>**Exiting Arena while the most recently run macro was one that got terminated for running too many instructions causes the game to freeze.**</u> Running a valid macro before exiting prevents the freeze.
- ⚠ <u>**Attempting to `!warp` to an invalid room freezes the simulation.**</u> Pausing and manually warping unfreezes the simulation.
- ⚠ <u>**Dying during macro execution sometimes makes the game not respond to `PAUSE` input.**</u>

### Performance issues
- ⚠ <u>**`!warp`ing to another room sometimes causes bellyglitch (where Slugcat's torso becomes invisible).**</u>
- A macro being called by itself through `>execute` - even indirectly, as in `A` calling `B` calling `A` - will reset its own state; the two different calls to `A` do not invoke unique instances of `A`.
- If Rain World does the thing where it switches to a different resolution while booting up in fullscreen, TAMacro's interface doesn't see where the cursor actually is.  Changing the window mode to windowed then back to fullscreen resolves this.