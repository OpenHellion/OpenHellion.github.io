---
title: Subsystems
---

Subsystems are static classes and persistent game objects that run under the hood to provide supporting functions for gameplay-related code.

The "settings" subsystem handles the underlying code and data required for changing the settings in-game.

The "controls" subsystem has the responsibility of keeping track of and storing key bindings as well as keeping track of input. Also has the possibility of making all bindings change at runtime.

"NakamaClient" handles the connections to the main server. The main server uses Nakama, and has resposibility for accounts and multiplayer connections. This is further explained on the [client-server communication overview](clientserver-overview) page.


Subsystem     |Starting scene
|-------------|-------------------
Settings      |InitialisingScene
Controls      |InitialisingScene
Localisation  |InitialisingScene
NakamaClient  |InitialisingScene
Globals       |None
SceneLoader   |None
SpriteManager |MainMenuScene
NetworkController|MainMenuScene
