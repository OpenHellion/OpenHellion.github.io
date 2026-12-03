---
title: Features/changelog
---

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Unreleased - yyyy.mm.dd

### Added

- Added multiplayer without depending on Steam and main server.
- Added log in screen.
- Added support for GNU/Linux and MacOS (untested).
- Added player and ship movement verification.
- Added radar tracking for player, corpses and items.

### Changed

- Updated to Unity 6.3.
- Make use of better text rendering features.
- Rewrote networking from scratch.
- Switched to a higher-resolution skybox.
- Keep player stabilisation always on.
- Made game window resizable.
- Use crunch compression to reduce size and improve loading speeds.
- Split coordinate system into solar system space and local space.
- Rebalanced radar ranges using dynamic formulas.

### Fixed

- Fixed integration with Discord and Steam.
- Fixed infinite falling bug.
- Fixed common desyncs.
- Fixed network message unreliability.
- Fixed random disconnects.
- Fixed countless small bugs.

### Removed

- Removed singleplayer.
- Removed proprietary third-party dependencies.
- Removed server browser.
- Removed broken volumetric lighting.

Based on Hellion 0.5.2.
