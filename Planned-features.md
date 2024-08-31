Following is a list of all currently planned features.

## Priority planned features
- [x] Load from multiple files.
- [x] Allow macros to execute each other.
- [ ] Introduce other conditions to check for flow control - at least the following:
  - [ ] when scug enters/exits pipe
  - [x] when scug reaches a certain x or y
  - [x] when scug is holding an object
  - [ ] when scug collides with a creature
- [x] Support recording macros in real-time.
  - [ ] Support recording room transitions for easier splitting of larger macros.
- [x] Support fastroll.
- [x] Hard-warp which affects all parts of Slugcat's state for easier control over initial conditions.

## Secondary planned features
- [x] Allow rebinding controls.
- [ ] Allow configuration of display panel's appearance.
- [x] Allow interfering with a macro during execution with manual inputs.  Currently, player input is disabled entirely during macro execution.
- [ ] Expose an API for creating custom commands.
- [ ] Support analog input beyond fastroll.