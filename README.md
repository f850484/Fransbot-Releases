# Fransbot: Rearmed

**An experimental AI opponent for OpenRA Red Alert.**

Fransbot is an AI opponent designed to provide a challenging, believable and entertaining skirmish experience without cheating.

Instead of relying on scripted attack waves, Fransbot uses strategic objectives, independent commanders and battlefield information to decide how to expand, defend and attack.

You can also play alongside Fransbot. Place a Beacon to ask allied bots to secure an area, raid an enemy building or send supplies to one of your buildings.

Choose between ten AI personalities in the lobby: Balanced, Raid, Fort, Air, Crawler, Duel, Horde, Fleet, Tech and Civil.

FransReplay lets you seek through a replay or continue playing from it. You can also take over an AI player in supported local replays and saves.

## Download

**Current prerelease:** Fransbot Rearmed RC8 for Windows x64.

- [Windows SDK installer](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.8/Fransbot-1.32.0-rc.8-Windows-SDK-Setup.exe)
- [Portable ZIP](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.8/Fransbot-1.32.0-rc.8-Windows-ReadyToRun.zip)
- [Release notes, corresponding source and checksums](https://github.com/f850484/Fransbot-Releases/releases/tag/v1.32.0-rc.8)
- [Previous RC7 release and downloads](https://github.com/f850484/Fransbot-Releases/releases/tag/v1.32.0-rc.7)

## Installation

Install the official OpenRA playtest-20261026 for Windows x64 and set up its Red Alert game content. Run the SDK installer, then open **Play Fransbot** from the Start menu. For the portable edition, extract the ZIP and open **Play-Fransbot.bat**.

Both editions verify the exact playtest files they read from your existing installation, including the original Red Alert font. Permission to redistribute the font remains unresolved. The RC8 downloads obtain it from your local installation.

Native Red Alert works offline once content is installed. To use optional Balance Iteration 5.10.0, choose **Install Balance Iteration** or run **Install-BI.bat**, then select the BI profile. All ten personalities are available in both profiles.

## FransReplay and multiplayer

Use **Replay** to watch a recording or **FransReplay** to seek and continue as the original human player. For local AI takeover from a supported replay or save, open **FransReplay Takeover** or **Take-Over.bat**. Use **Play Fransbot** for multiplayer and have every player select a matching Fransbot rules profile.

RC8 saves the specialist production timers used by engineer demand. Both engine configurations use the [independent squad evaluator](https://github.com/f850484/OpenRA-FuzzyInference), which removes the previous fuzzy library dependency. Its benchmark measures the evaluator itself.

## Feedback and bug reports

Feedback is always welcome!

Please use [GitHub Issues](https://github.com/f850484/Fransbot-Releases/issues) to report problems. A description of what happened, your map and settings, and a replay or log if available are all helpful.

## About this repository

This public repository hosts Fransbot releases and feedback. Development happens in a private repository, and matching source code is included with each release.

Fransbot is an independent community project, not an official OpenRA release.
