# larp — tomriopel's fork

Fork of **[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp)**, kept up to date with upstream.
For the project itself (install, settings, troubleshooting), see the original repository.

This repository = upstream **+ the changes below**, not yet merged upstream.

## Changes

### 1. Optional CPU reverb — PR [#505](https://github.com/gamingwithhomie/larp/pull/505)
`crates/larp-hle/src/modules/dsp.rs`

- `LARP_DSP_REVERB=0`: skips the convolution reverb computed on the CPU (dry sound, gain kept).
- Without the variable: original behaviour. Meant as an A/B test against stuttering.

### 2. Owned add-on (Ultimate Edition) for owners — PR [#523](https://github.com/gamingwithhomie/larp/pull/523)
`crates/larp-hle/src/modules/xstore.rs`, `apps/larp/src/run.rs`, `settings/`, `locales/`

- **On by default in this fork** (since v1.2.3-tom1): the game gets a valid licence for the add-on (`9PN4LLBR8RCH`, the Ultimate Edition Upgrade), for players who **own it**. Turn it off in **F10 → Display → Add-ons → Add-on from my account**, then restart the game.
- Or `LARP_OWNED=<id,...>` in the launcher (the menu row then shows the variable's value and is locked).

### 3. New F10 menu by default
`crates/larp-hle/src/settings/menu.rs`

- The new menu style (tabs, **Display → Add-ons** section…) is shown by default instead of the classic panel.
- The classic panel is still available: **Picture → Menu style → classic** (saved in `menu_style.ini`).

### 4. Cursor hidden while the controller is in use (auto mode)
`crates/larp-hle/src/modules/gameinput/mouse.rs`, `gameinput.rs`

- With `LARP_CONTROLS=auto` (the default), mouse & keyboard stay usable, and the cursor disappears over the game as soon as a controller is pressed. Moving the mouse brings it back; a click takes it for mouse & keyboard as usual.
- Upstream only hides it in controller-only mode (`LARP_CONTROLS=pad`), where mouse & keyboard are off.

### 5. Hard frame-rate cap (`LARP_FPS_LIMIT`)
`crates/larp-gpu/src/reflex.rs`, `slfg.rs`

- `LARP_FPS_LIMIT=<fps>` in the launcher: Reflex caps the rendered frames a second (before frame generation). Needs Reflex on.
- The `frame_rate` setting is only the game's target: at 40 it overshoots to ~47. Without the variable: original behaviour.

## Updates

The `main` branch = merged `upstream/main` + the PRs above merged again for each new version (plus changes 3, 4, 5 and the add-on on by default, specific to this fork; #505 and #523 were closed upstream without being merged). A PR is dropped from here once it is merged upstream (#515, the audio stutter fix, is upstream since v1.1.8). History is never rewritten.

## Building

```
cargo build --release -p larp
```
Then copy `target\release\larp.exe` into `Larp\bin\`.

## Credits and license

All credit for the project goes to [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp) and its sources ([VIctory](https://github.com/Marvisak/VIctory), [Darner](https://github.com/tyr0nsur/Darner), [XCL](https://github.com/ivall/xcl)), and to the authors of PRs #515, #505 and #523.

Licensed under **GPL-3.0-or-later**, see [LICENSE](LICENSE).
