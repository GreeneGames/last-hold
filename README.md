# Last Hold

Windows playtest downloads.

**Hold the line. Co-op drone defense.**

**[Download Last Hold Launcher](https://github.com/GreeneGames/last-hold/releases/download/launcher-v1.2.0/Last.Hold.Launcher.exe)**

1. Save the launcher in a folder of your own on a Windows 10/11 computer (64-bit) and open it.
2. Choose **Install game**. Once the download finishes, choose **Play**.
3. Open the launcher again to check for updates. Close the game before installing an update.
4. When a new launcher is ready, it asks: **Update now** or **Later**. It closes and opens again by itself.

**Windows SmartScreen.** The launcher is not code-signed yet, so Windows may show
"Windows protected your PC" the first time you open it. Choose **More info**, then
**Run anyway**.

Last Hold is made with Unreal Engine 5 and needs a graphics card that runs current
Unreal Engine 5 games. Window mode, resolution and frame limit are saved automatically.
An installed game can be played offline. Interrupted downloads continue where they
stopped. **Repair** replaces damaged game files without touching your saves. Updates
download only the parts of the game that changed.

The launcher uses .NET Framework 4.8, included in current Windows 10/11 installations;
no other software or GitHub account is needed. Launcher updates are verified before they
replace the launcher, and the previous launcher comes back if the new one fails to start.

## Co-op

In the main menu, one player chooses **Host a game**. The others choose **Join a game** and pick it from the
list. The host can set a password. Every player needs the same version, so update in the launcher first.

You can also host at your own address, for players in the same house or on a VPN.

## Files

Saves and game settings: `%LOCALAPPDATA%\LastHold\Saved`
Installed game: `%LOCALAPPDATA%\LastHoldLauncher\game`

This repository distributes compiled playtest builds; the development repository is
separate. Engine and asset notices are included with the game in its `Licenses` folder.

[Release notes and earlier builds](https://github.com/GreeneGames/last-hold/releases)
