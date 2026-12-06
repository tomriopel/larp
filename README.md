# larp — tomriopel's fork

Fork of **[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp)**, kept up to date with upstream.
For the project itself (install, settings, troubleshooting), see the original repository.

This repository = upstream **+ the changes below**, not yet merged upstream.

## Changes

### 1. Stuttering audio — PR [#515](https://github.com/gamingwithhomie/larp/pull/515)
`crates/larp-hle/src/modules/audio.rs`

- The game's mixer no longer waits for XMA decoding: each voice has two separate locks (decoder / output ring), and the mixer only takes the short one.
- The decoder publishes one block per voice per round, in turn, instead of filling a whole voice before the next.
- Version 2 (commit `1f44510`): the XMA context fields shared with the game are read and written under the short lock.

Measured in game (loopback capture, while driving): ~7 audio dropouts per 5 s → ~3.

### 2. Optional CPU reverb — PR [#505](https://github.com/gamingwithhomie/larp/pull/505)
`crates/larp-hle/src/modules/dsp.rs`

- `LARP_DSP_REVERB=0`: skips the convolution reverb computed on the CPU (dry sound, gain kept).
- Without the variable: original behaviour. Meant as an A/B test against stuttering.

### 3. Ultimate Edition for owners — PR [#523](https://github.com/gamingwithhomie/larp/pull/523)
`crates/larp-hle/src/modules/xstore.rs`, `apps/larp/src/run.rs`, `settings/`, `locales/`

- **F10 → Display → Edition → I own the Ultimate Edition**, then restart the game: a valid licence for the Ultimate Edition Upgrade (`9PN4LLBR8RCH`), for players who **own it**.
- Or `LARP_OWNED=<id,...>` in the launcher (the menu row then shows the variable's value and is locked).

### 4. New F10 menu by default
`crates/larp-hle/src/settings/menu.rs`

- The new menu style (tabs, **Display → Edition** section…) is shown by default instead of the classic panel.
- The classic panel is still available: **Picture → Menu style → classic** (saved in `menu_style.ini`).

## Updates

The `main` branch = merged `upstream/main` + the PRs above merged again for each new version (plus changes 4 and the Ultimate row display fix, specific to this fork). A PR is dropped from here once it is merged upstream. History is never rewritten.

## Building

```
cargo build --release -p larp
```
Then copy `target\release\larp.exe` into `Larp\bin\`.

## Credits and license

All credit for the project goes to [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp) and its sources ([VIctory](https://github.com/Marvisak/VIctory), [Darner](https://github.com/tyr0nsur/Darner), [XCL](https://github.com/ivall/xcl)), and to the authors of PRs #515, #505 and #523.

Licensed under **GPL-3.0-or-later**, see [LICENSE](LICENSE).
