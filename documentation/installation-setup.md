---
title: Installation and setup
description: "How to download and play OpenHellion, including setting up a HELLION server."
---

This guide will help you download the game and set up your server.

> Although the game is very much playable, it is still in pre-release. Only play with people you trust, as security cannot be guaranteed. Authentification works by hashing your self-chosen username, so other people can easily log into your "account".

## Minimum requirements

* 3 GB of disk space
* 4 GB of RAM
* CPU @ 4 GHz & 4 cores
* Vulkan or DirectX 11 support

Any relatively modern desktop CPU and graphics card should work. OpenHellion is more optimised than the original game, with the most gain for newer devices.

## 1. Running the client

Playing (even singleplayer) requires you to set up a client to play on, and a server for you to connect to, as singleplayer has been removed. You don't need to download the server if you have a friend that can host it for you.

Download the client files for your operating system at the [GitHub releases page](https://github.com/OpenHellion/OpenHellion/releases). Because GitHub has a size limit on its packages, the game is split into two downloads. To open it, download and install [7-Zip](https://www.7-zip.org/), download 001 and 002 into the same folder, and open 001 in 7-Zip.

> If you don't want to download 7-Zip, you can rename the files to remove the .001 and .002, and extract them into the same folder. Should work just as fine.

Then simply drag the folder inside that zip-file outside so it becomes a regular folder, and run `HELLION.exe` to start the game. Windows will probably show a Microsoft SmartScreen warning when opening Hellion. This is because [we don't pay Microsoft $10 per month](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).

> You may additionally [configure your game](configuring) by adding a `Properties.ini` file in the same folder as `HELLION.exe`.

## 2. Set up the server

Download the server from the [GitHub releases page](https://github.com/OpenHellion/OpenHellion/releases), ensuring that its version is the same as the client. To run the server, you also need [Microsoft's dotnet runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0/runtime) (choose for console apps).

Extract the downloaded zip-file into its own folder, and open the provided `GameServer.ini` file to [configure your server](configuring).

Run `HellionServer.exe` and the server should start on the port you provided in `GameServer.ini`.

> If you want to play with friends, you will have to either [port forward](https://portforward.com/) or set up a mesh VPN.

## 3. Connect to the server

If you are hosting the server on the same computer or network, it should show up in the server list screen automatically.
