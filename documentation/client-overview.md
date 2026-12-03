---
title: OpenHellion client
---

[The client](https://github.com/OpenHellion/OpenHellion/tree/main/Client) is the part of the project that most players interact with. It contains all of the graphical assets, handles rendering, and serves as an interface to the player.

The client runs simulation in a `WorldScene`, that is opened when the client connects to a server. All stations, ships and asteroids are Unity scenes that are spawned into the game when needed.
