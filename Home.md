This wiki is intended to track progress as CC65 is updated to support the Commander X16 r37 rom.  Ultimately changes in this fork will be submitted upstream as a pull request.

## Changes
- cx16.h - updates to `__vera` structure for full Vera registers
- fixes for `waitvsync()` and `kbhit()`
- fixes for `get_tv()` and `set_tv()`
- cx16.inc - some updates for kernal address changes and full Vera registers (work in progress)
- update for `bordercolor()` to access VERA `DC_BORDER` register directly

## Related changes
- See https://github.com/CJLove/x16-demo/tree/r37-fix for updates to the cc65-sprite and cc65-audio demo programs

## Tests
- See https://github.com/CJLove/x16-cc65-testprogs for a collection of small test programs exercising cx16.lib functions potentially affected by the port to r37.

## Status
- PR https://github.com/cc65/cc65/pull/1029 submitted to CC65
