---
title: "HELLION and OpenHellion FAQ"
description: "Frequently asked questions about HELLION and OpenHellion. How can I download and play HELLION?"
---

## About HELLION

### Is HELLION still playable?

Yes, it is possible to play HELLION through OpenHellion. While the original has been taken off Steam permanently, OpenHellion is free and open-source, and therefore possible to play without any other requirements. The game is still in pre-release, as was the original, so don't expect a bugfree experience. Read our [installation and setup](documentation/installation-setup) guide to get started!

### What happened to HELLION?

The Serbian company Zero Gravity started development on HELLION in 2015, but because of high development costs and diminishing sales, development was stopped in 2019 and the game was finally taken off Steam in March 2020. In 2022, Zero Gravity was dissolved, and the legal status of the game has remained uncertain since. Read more about HELLION's history on [our about page](pages/about).

### Why can't I buy HELLION on Steam?

It's not possible to buy HELLION because the developers shut it down and Steam keys are rare to find, and anyone trying to sell HELLION keys to you is likely scamming you. Since it was taken off Steam, there has been no legal way you can get an official copy of the game other than by contacting key resellers. Before shutting down, the developers did generate a lot of Steam keys that could give you access to the game, but how many of these keys are left is unknown. If you want to gain access to these keys you need to buy them from a key reseller, which are often scams. We therefore strongly advise against buying from resellers.

## About OpenHellion

### What is OpenHellion?
OpenHellion is a fully reverse-engineered reconstruction of HELLION that is non-commercial and free and open-source. We started this project in autumn 2022 to let players that didn't own the original game be able to avoid resellers and Steam family sharing, and play the game directly; we wanted to preserve and develop a game we love for the future.  Read more on [our about page](pages/about).

OpenHellion is almost identical to HELLION, but some changes have been made. OpenHellion was started by decompiling the latest release of HELLION, and we still use the same rich presence on Discord and Steam. Although we started from the latest release of HELLION, we have rewritten large parts of the codebase, cleaned up bloat, and fixed bugs. We want to continue development and make Zero Gravity's vision for the game a reality.

### Is OpenHellion free?

OpenHellion is, and always will stay, free. Our philosophy is open development where contributions are made through effort and time, not money. We therefore won't accept donations, but we gladly accept contributions instead.

### Do I need to own HELLION to play?

No, OpenHellion has removed all dependencies HELLION had on Steam and Zero Gravity, so it's completely dependency-free. A central point to building OpenHellion has been liberating the game for people that didn't own the game, and we have therefore spent a lot of time on removing the dependencies HELLION had.

### How is OpenHellion different from Hellion Rescue Project?

Before we started OpenHellion, a rescue project called Hellion Rescue Project (HRP) was started to fix HELLION. This project was organised as a proprietary freemium project with a leadership not accepting contributions other than money, and they also require you to own a game that is impossible to buy. OpenHellion is free and open-source, enabling anyone to audit, contribute, fork, or study.

Other significant advantages are:
1. We can take advantage of better technology, for example by using more recent releases of Unity, dotnet, and Wwise, improving performance and enabling new features.
2. We are not limited by patching the original game binaries, making it significantly easier to make large changes.
3. This project is open-source and can be forked, edited, studied and audited by anyone.
4. You can run your own infrastructure, as the project does not depend on the original in any way.

### Is OpenHellion legal?

It is legal until it isn't. Since there are no legitimate vendors selling the game, this is a strictly non-commercial project, and we've made major changes to the game, we consider OpenHellion fully legal under international intellectual property law, Serbian law, and EU law. In addition to this, Zero Gravity has been dissolved, so it is unknown if anybody even owns the intellectual property of the original game. If there is a rightsholder that feels as if their rights have been infringed by this non-commercial project, they can contact us on [our Discord](https://discord.gg/mwERRgGyTv).

## Playing

### How do I download and install OpenHellion?

1. [Download the client](https://github.com/OpenHellion/OpenHellion/releases), extract the zip, and run the exe.
2. (Optional) [Download the server](https://github.com/OpenHellion/OpenHellion/releases), extract the zip, configure the `.ini` file, run the exe.
3. Launch the client and add the IP of the server you want to connect to. Local servers show up immediately.

Read our full detailed guide in our [installation & setup page](documentation/installation-setup).

### What are the system requirements?

Any relatively modern computer should run the game fine. Having a dedicated graphics card is strongly recommended, but even stronger newer integrated graphics cards may run the game fine. OpenHellion is more optimised than the original game, with the most gain for newer devices.

Minimum requirements:
* 3 GB of disk space
* 6 GB of RAM
* CPU @ 4 GHz & 4 cores
* Vulkan or DirectX 11 support

### Does it run on Linux, macOS or Steam Deck?

OpenHellion client and server should in theory support Linux and macOS, but it has never been tested. Most Windows dependencies are removed, but we need people running these systems to test the game.

### Can I play singleplayer?

Singleplayer was removed to make development easier, but hosting your own server is as simple as downloading the server, extracting the zip, and opening the exe. The server list screen will automatically identify running servers on your local network.

### How do I play with friends?

The easiest way to play with your friends is hosting your own server and [port forwarding](https://portforward.com/) your IP or using a mesh VPN (like Hamachi and Tailscale). We don't offer paid hosting, and original HELLION servers don't work with OpenHellion.

### Is it safe?

Yes and no, it depends on what you deploy and mean by safe. Both the client and server are completely safe to run on your system. Depending on how early you play the game, Windows will probably show a Microsoft SmartScreen warning when opening Hellion. This is because [we don't pay Microsoft $10 per month](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/smartscreen-reputation).

In addition, connections between client and server are not encrypted, so all communication is vulnerable to man-in-the-middle attacks and predatory servers, and in the current version of the game, authentication is done by hashing your self-chosen username on start. Someone can in theory choose the same username as you and log into your player, so **you should only play on networks and servers you trust**.

### Will my old saves or servers work?

No, old saves won't work. While OpenHellion is based on HELLION, much of the game has been rewritten, causing all HELLION saves to break in OpenHellion.

## Community and development

### Is OpenHellion still being developed?

Yes, OpenHellion is in its most active period in history. You can follow our progress on our [Discord](https://discord.gg/mwERRgGyTv), [GitHub](https://github.com/OpenHellion/OpenHellion/issues), and our [roadmap](https://github.com/orgs/OpenHellion/projects/4/views/6).

### How can I contribute?

There are many ways to contribute. You can contribute to code and level design by setting up your own local development build of OpenHellion following [our compilation guide](documentation/compilation-guide), and then fixing issues on [our development board](https://github.com/orgs/OpenHellion/projects/4/views/6). You may also help by testing and [reporting bugs and proposing new features](https://github.com/OpenHellion/OpenHellion/issues). [Join our Discord](https://discord.gg/mwERRgGyTv) to discuss in more detail how you can contribute.

### Where can I get help or report a bug?

If you are encountering problems that are not bugs, or you are wary of writing a formal report, talk with us [on Discord](https://discord.gg/mwERRgGyTv). You can report bugs [on our GitHub](https://github.com/OpenHellion/OpenHellion/issues/new/choose).
