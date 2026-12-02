# Fransbot: Rearmed

**An experimental AI opponent for OpenRA Red Alert. Fight against it, fight alongside it, or take command yourself.**

Fransbot is designed to provide a challenging, believable and entertaining skirmish experience without cheating. Instead of relying on scripted attack waves, it uses strategic objectives, independent commanders and battlefield information to decide how to expand, defend and attack.

## RC8 is here!

**Version 1.32.0-rc.8 | OpenRA Playtest 20261026 | Windows x64**

[**Download the Windows installer**](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.8/Fransbot-1.32.0-rc.8-Windows-SDK-Setup.exe) |
[Portable ZIP](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.8/Fransbot-1.32.0-rc.8-Windows-ReadyToRun.zip) |
[Release notes and source code](https://github.com/f850484/Fransbot-Releases/releases/tag/v1.32.0-rc.8)

RC8 focuses on easier installation, compatibility and a more reliable foundation for future AI development.

### What's new in RC8?

- **Windows SDK installer:** Install Fransbot with a familiar setup wizard, Start menu shortcuts and an uninstaller. The portable ZIP is still available.
- **Balance Iteration 5.10.0:** Updated support for the latest pinned BI rules, including the faction-specific spy restrictions on fake production buildings.
- **Improved save/load behavior:** Specialist production timers are now saved and restored instead of being reinitialized when loading a game.
- **Independent fuzzy inference:** The former FuzzyLogicLibrary dependency has been replaced in both the ordinary play and local takeover engines. The new evaluator is licensed under GPL-3.0-or-later.
- **Extensive regression testing:** Native Red Alert, BI, all ten Fransbot personalities, stock bots, Allied Beacon commands, multiplayer and FransReplay have been tested.

## Play your way

### Ten AI personalities

Choose from ten different AI personalities in the skirmish or multiplayer lobby. Each has its own strategic approach, from aggressive attacks to defensive play and specialized forces.

| | | |
| --- | --- | --- |
| Balanced | Raid | Fort |
| Air | Crawler | Duel |
| Horde | Fleet | Tech |
| Civil | | |

All ten are available in both Native Red Alert and Balance Iteration 5.10.0.

### Give orders to your AI allies

Fransbot is not just an opponent. You can play alongside it and use Allied Beacons to coordinate with your AI teammates:

| Place a beacon on... | Request |
| --- | --- |
| A location on the battlefield | **SECURE:** Secure the area. |
| An enemy building | **RAID:** Attack the target. |
| One of your own buildings | **SUPPLY:** Send financial support. |

### Replay it. Continue it. Take over.

FransReplay lets you revisit a match from a different perspective:

- **Replay:** Watch a recording.
- **FransReplay:** Seek through a replay and continue playing as the original human player.
- **FransReplay Takeover:** Take control of an AI player in a supported local replay or save.

Use the ordinary **Play Fransbot** launcher for multiplayer, with matching Fransbot rules profiles on all clients. Use the separate takeover launcher for local AI seat transfers.

## Installation

**Requirement:** Install the official [OpenRA Playtest 20261026](https://github.com/OpenRA/OpenRA/releases/tag/playtest-20261026) for Windows x64 and set up its Red Alert game content first. Both Fransbot distributions require this existing installation.

### Option 1: Windows installer (recommended)

1. Download the [RC8 Windows SDK installer](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.8/Fransbot-1.32.0-rc.8-Windows-SDK-Setup.exe).
2. Run the installer.
3. Open **Play Fransbot** from the Start menu.

### Option 2: Portable ZIP

1. Download the [RC8 ReadyToRun ZIP](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.8/Fransbot-1.32.0-rc.8-Windows-ReadyToRun.zip).
2. Extract the archive.
3. Run **Play-Fransbot.bat**.

To use optional Balance Iteration 5.10.0, choose **Install Balance Iteration** or run **Install-BI.bat**, then select the BI profile.

For local AI takeover, open **FransReplay Takeover** or run **Take-Over.bat**.

Native Red Alert works offline once content is installed. Both editions verify the exact playtest files they read from your existing installation, including the original Red Alert title font. Permission to redistribute that font remains unresolved, so the RC8 packages obtain it from your local installation rather than bundling it.

## Under the hood: a smaller fuzzy evaluator

RC8 replaces the original fuzzy library with a lightweight C# implementation tailored to OpenRA's two built-in inference policies, Default and Rush. The primary motivation was licensing; the performance improvement was a welcome bonus.

The replacement matched the original in **6,427,976 comparisons across the two engine configurations, with zero observed mismatches**. Earlier per-call benchmarks measured approximately 32x faster Default evaluation and 93x faster Rush evaluation, with zero managed allocations per call.

These figures describe the fuzzy evaluator, not Fransbot or the entire game engine.

The implementation, mathematical specification, tests and integration guide are available separately at [OpenRA-FuzzyInference](https://github.com/f850484/OpenRA-FuzzyInference).

## Release validation and known limitations

RC8 passed the following validation:

- All ten Fransbot personalities and four stock bots, in Native RA and BI.
- Eight two-client synchronization tests through 3,000 world ticks each.
- Two reloads of the same RC8 save with matching state and replay packets through tick 720.
- Long-running matches on Pitfight, Chernobyl and Ore Gardens.
- FransReplay, local AI takeover and Allied Beacon fixtures.
- Independent reproduction of all 96 installed payload files.
- Installation, launch, normal exit and uninstallation checks on the published Windows downloads (uninstallation applies to the installer).

RC8 is still an experimental prerelease. A reloaded game may develop differently from an uninterrupted match, an inherited limitation also observed in RC7. Matching multiplayer profiles are required. Replay and save compatibility depends on the supported recording and rules profile. Linux and macOS have not been validated for this release.

## Downloads and source code

| File | Download |
| --- | --- |
| Windows SDK installer | [EXE](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.8/Fransbot-1.32.0-rc.8-Windows-SDK-Setup.exe) |
| Portable ReadyToRun | [ZIP](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.8/Fransbot-1.32.0-rc.8-Windows-ReadyToRun.zip) |
| Corresponding source | [Source ZIP](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.8/Fransbot-1.32.0-rc.8-SOURCE.zip) |
| SHA-256 checksums | [SHA256SUMS.txt](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.8/SHA256SUMS.txt) |

[Previous RC7 release and downloads](https://github.com/f850484/Fransbot-Releases/releases/tag/v1.32.0-rc.7) remain available.

## Feedback and bug reports

Feedback is always welcome! If Fransbot does something unexpected, please report it through [GitHub Issues](https://github.com/f850484/Fransbot-Releases/issues). A description of what happened, your map and settings, and a replay or log if available are all helpful.

## About this repository

This public repository hosts Fransbot releases and feedback. Development happens in a private repository, and matching source code is included with each release. Use the corresponding source ZIP listed above, rather than GitHub's automatically generated repository source archives.

Fransbot is an independent community project, not an official OpenRA release.
