---
title: Features/changelog
description: "New features, changes and fixes in OpenHellion compared against ZeroGravity's original HELLION."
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

- Updated client to Unity 6.3 and server to dotnet 10.
- Make use of better text rendering features.
- Rewrote networking from scratch.
- Switched to a higher-resolution skybox.
- Keep player stabilisation always on.
- Made game window resizable.
- Use crunch compression to reduce size and improve loading speeds.
- Split coordinate system into solar system space and local space.
- Rebalanced radar ranges using dynamic formulas.
- Moved radar detection to server.
- Star dust shows when accelerating instead of at selected radar target.
- Pivots and objects they contain no longer share guid.
- Switched out Bullet physics with Jitter2.Double.
- Make respawn not need to load the world from scratch (respawning in same ship is almost instant).

### Fixed

- Fixed integration with Discord and Steam.
- Fixed infinite falling bug.
- Fixed common desyncs.
- Fixed network message unreliability.
- Fixed random disconnects.
- Fixed main menu being loaded in backgrounde even when in game.
- Fixed vent sound.
- Fixed jumping off ladder in 0G disabling jetpack.
- Fixed spawning sideways in rotating ship.
- Fixed SOE jetpack not working with level 1 suit.
- Fixed differences between server and client in euler angles calculation.
- Fixed server main loop watcher.
- Fix orbit teleporting vessel to the other side of the celestial body on flybys.
- Fixed stabilisation making player immune to depressurisation push.
- Fixed shaft door, MKII docking door, and SARA's inner door not triggering sounds.
- Fixed fire extinguisher animations.
- Fixed self destruct timer not counting.
- Fixed countless small bugs.

### Removed

- Removed singleplayer.
- Removed proprietary third-party dependencies.
- Removed broken volumetric lighting.
- Removed client side orbit simulations.

Based on Hellion 0.5.2.
