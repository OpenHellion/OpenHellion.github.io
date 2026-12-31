---
title: Compilation guide
description: "How to compile OpenHellion's client and server from source by setting up Unity, Wwise and dotnet."
---

This article will teach you how to compile the game from source to be able to contribute or build your own experience.

## Minimum requirements
* 30 GB of disk space
* 16 GB of RAM
* Windows or Linux x64

Processor and graphics card shouldn't matter much, but it has to at least run Unity; Settings can be modified to increase performance.
Wwise blocks client compilation on Linux, but [this might get fixed in the future](https://github.com/orgs/OpenHellion/projects/4/views/6).

## 1. Prerequisites
Before you start, create an Audiokinetic account and apply for a modding licence on [their website](https://www.audiokinetic.com/en/profile/school/6808/). This is free and you should get your licence within two working days.

Make sure you also create a Unity account so you can open Unity Hub and editor.

**(Optional)** Install [Git](https://git-scm.com/) or [GitHub Desktop](https://desktop.github.com/download/) to have a reliable way to download the source.

Download and install [Unity Hub](https://unity.com/) and the [Audiokinetic launcher](https://www.audiokinetic.com/en/wwise/overview/) from their official websites. Download the Unity version described on the [OpenHellion git repository](https://github.com/OpenHellion/OpenHellion) using Unity Hub.

Download the [latest version of dotnet 10](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) and install it.

Download the source from [https://github.com/OpenHellion/OpenHellion](https://github.com/OpenHellion/OpenHellion) into a folder you choose. Simplest is to use execute following command in the folder you with to build the client and the server (needs [Git](https://git-scm.com/)):

```sh
git clone https://github.com/OpenHellion/OpenHellion
```

This will take some time depending on your internet connection. Do not open the client in Unity yet.

## 2. Setting up Wwise

> If you are on Linux, skip the Wwise installation and apply the changes of the [pull request to replace Wwise with Unity Audio](https://github.com/OpenHellion/OpenHellion/pull/44) onto your own project.

Log in on the Audiokinetic launcher, and open the Unity tab. Locate the `Client` subfolder under the install you downloaded on the last step, and after some time it will appear in the list. Then download the Wwise SDK version required by the project in the `Wwise` tab. Open the Wwise project to test if the Wwise is installed.

> If this doesn't work, you may try to run the Unity editor directly by opening `WorldScene` in the `Client` subfolder.

After obtaining a lisence open the Audiokinetic launcher again and navigate to the `Projects` tab. After refreshing for some time, the project should pop up and you can set a licence.

Open the project in Wwise, set your platform in the dropdown in the upper-left corner. Afterwards, navigate to SoundBanks in the Project Explorer window, right click `SoundBanks`, and click on `Generate Soundbanks` for current platform.

![alt text](res/generate-soundbanks.png)

Finally, open the Unity editor using the Audiokinetic launcher. This will take some time depending on the speed of your computer because this step imports all files and compiles the code, something that will increase the size of your installation.

## 3. Building client and server

To build a release build, run `dotnet run BuildRelease.cs` in the OpenHellion folder. This builds the client and server for you.

You can alternatively build the client and server in debug mode manually. This is as simple as opening the client

Run the server using `dotnet run` in the `Server` folder, located inside of the `OpenHellion` folder you downloaded in step 1. Dependencies should be installed by itself, which will cause the first compile to be slow.

## 4. Troubleshooting
If these steps were followed correctly, OpenHellion should compile fine.

### Wwise is placed at a path that has a space in it
Simply reinstall Wwise in a directory that has no spaces in its path.

Please take contact on the Discord if you have issues: [https://discord.gg/mwERRgGyTv](https://discord.gg/mwERRgGyTv)
