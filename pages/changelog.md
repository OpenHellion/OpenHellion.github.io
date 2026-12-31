---
title: Features/changelog
description: "New features, changes and fixes in OpenHellion compared against ZeroGravity's original HELLION."
---

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 1.0-rc1 - 31.12.2026

### Added

- Added multiplayer without depending on Steam and main server.
- Added log in screen.
- Added support for GNU/Linux and MacOS (untested).
- Added player and ship movement verification.
- Added radar tracking for player, corpses and items.
- Added jetpack autostabilistaion, configured in settings.

### Changed

- Updated client to Unity 6.3 and server to dotnet 10.
- Upgraded to Universal Render Pipeline in Unity.
- Rewrote networking from scratch.
- Made game window resizable.
- Use crunch compression to reduce size and improve loading speeds.
- Split coordinate system into solar system space and local space.
- Rebalanced radar ranges using formulas from real data and moved radar to server.
- Star dust shows when accelerating instead of at selected radar target.
- Pivots and objects they contain no longer share guid.
- Switched out Bullet physics with Jitter2.Double.
- Make respawn not need to load the world from scratch (respawning in same ship is almost instant).
- Made it possible to change tracked quest in quest journal.
- Made it possible to equip suit directly from corpse and attach point.
- Split main menu and the game internally, so only one can be active at a time.

### Fixed

- Fixed integration with Discord and Steam.
- Fixed infinite falling bug.
- Fixed ragdoll standing up sideways or outside of ship.
- Fixed spawning sideways in rotating ship.
- Fixed spawning hundreds of meters away when exiting ship.
- Fixed long depressurisation making player fall through floor.
- Fixed elevator platform.
- Fixed cargo module's doors not checking if it is safe to open.
- Fixed bugs caused by other player pushing you.
- Fixed network message reliability.
- Fixed random disconnects.
- Fixed vent sound.
- Fixed jumping off ladder in 0G disabling jetpack.
- Fixed SOE jetpack not working with level 1 suit.
- Fixed differences between server and client in euler angles calculation.
- Fixed server main loop watcher.
- Fixed orbit mechanics teleporting vessel to the other side of a celestial body on flybys.
- Fixed stabilisation making player immune to depressurisation push.
- Fixed shaft door, MKII docking door, and SARA's inner door not triggering sounds.
- Fixed fire extinguisher animations.
- Fixed magazine reloading not always picking magazine in inventory with most ammo.
- Fixed refinery not letting you vent from attach point.
- Fixed self destruct timer not counting.
- Fixed broken icons in glossary.
- Fixed countless small bugs.

### Removed

- Removed singleplayer.
- Removed most proprietary third-party dependencies.
- Removed broken volumetric lighting.
- Removed client side orbit simulations.
- Removed Unity analytics.

### Known issues
Only play with people you trust, as there is no authentification!

- Players ids come from their usernames, so other people can log into your player by choosing your username.
- Character deletion has been disabled.
- Character creation has no limit.
- Modified clients can easily cheat, as much of the code is still client-authoratative (like vanilla).
- Ragdolls from depressurisation might rarely knock you out of the ship, make sure to always have oxygen and jet fuel in your suit.
- Items and corpses do not simulate on other clients.
- Ship movement is still laggy (needs a new ownership system).
- Stabilising to ship sometimes moves you away slightly (fixed by not moving when holding shift).

These issues will be fixed before 1.0.

Continues from Hellion 0.5.2.
