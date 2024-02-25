Following is a list of known issues with TAMacro v0.5.0.x.
- A macro being called by itself through `>execute` - even indirectly, as in `A` calling `B` calling `A` - will reset its own state; the two different calls to `A` are not unique instances.  This can result in an infinite instruction loop.
- The display panel text doesn't look great.
- The display panel resets when the simulation is restarted, even if macros are still loaded.
- `DisplayPanel.Update()` frequently raises an `ArgumentOutOfRangeException`.