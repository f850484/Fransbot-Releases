# Fransbot: Rearmed

Fransbot is an experimental computer opponent for OpenRA Red Alert. Fight against it, play alongside it, or take over a game yourself.

## RC13 for Windows

**Version 1.32.0-rc.13 | OpenRA Playtest 20261026 | Windows x64**

[Windows installer](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.13/Fransbot-1.32.0-rc.13-Windows-SDK-Setup.exe) · [Portable ZIP](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.13/Fransbot-1.32.0-rc.13-Windows-ReadyToRun.zip) · [Release notes and source](https://github.com/f850484/Fransbot-Releases/releases/tag/v1.32.0-rc.13)

### What's new?

RC13 keeps the RC12 Ground RAID improvements and improves three everyday situations. Engineers can wait for an observed static guard blocking a legacy bridge repair to be removed, then reassess the route and only repair after reaching the approved endpoint. The bot can request a support mechanic for a visible, realistically recoverable local wreck. New saves preserve SpecOps scan timing; older compatible saves use a steady fallback. Automatic wall clearance and modern bridge support are not included.
Balance Iteration still has one separate **BI-bot**, designed for the pinned BI 6.0 development rules rather than reusing the Native personalities. It is an experimental opponent. Supply-truck logistics still need work, and some older BI custom maps are incompatible.

## Play your way

In **Native Red Alert**, choose from ten Fransbot personalities: Balanced, Raid, Fort, Air, Crawler, Duel, Horde, Fleet, Tech and Civil. RC13 retains the Ground RAID performance work from RC12; the ten personalities otherwise keep their existing tactics. Play alongside them and use Allied Beacons to request SECURE, RAID or SUPPLY from your AI allies.

For **Balance Iteration**, run the optional BI installer and select Balance Iteration in the Skirmish menu. There is only BI-bot in this profile. Native is not changed. The BI 6.0 development snapshot is not the final stable BI release.

FransReplay lets you watch and seek recordings, or use the separate Takeover launcher to take control of an AI player in supported local replays and saves. Multiplayer requires matching releases and profiles. The Fransworld campaign map remains a non-playable preview under Single Player > Missions.

## Installation

1. Install the official [OpenRA Playtest 20261026](https://github.com/OpenRA/OpenRA/releases/tag/playtest-20261026) for Windows x64 and complete its Red Alert content setup.
2. Download the installer and run it, or extract the entire portable ZIP.
3. Open **Play Fransbot** from the Start menu, or run **Play-Fransbot.bat** in the portable folder.

Native works offline after content setup. To use BI, choose **Install Balance Iteration** or run **Install-BI.bat**. Only after your consent, the installer obtains the exact pinned text rules directly from the [Balance Iteration author](https://github.com/tttppp/ora-balance-iteration/tree/9d3d1b8217f7834af92c102a171a98032edac83e). No BI rules, artwork or audio are bundled here. Red Alert game data and fonts come from your existing OpenRA installation. Keep RC9 if you want to open legacy BI 5.10 replays or maps that assume the previous bots.

## Feedback

RC13 is a release candidate. We welcome reports about actual games, performance or installation. Please include the version, rules profile, map, what happened, and the replay/debug log if available. [Report an issue](https://github.com/f850484/OpenRA-Fransbot/issues).

Fransbot is licensed under GPL-3.0-or-later. [Development repository](https://github.com/f850484/OpenRA-Fransbot) · [All releases and corresponding sources](https://github.com/f850484/Fransbot-Releases/releases).

