# Fransbot: Rearmed

Fransbot is an experimental computer opponent for OpenRA Red Alert. Fight against it, play alongside it, or take over a game yourself.

## RC12 for Windows

**Version 1.32.0-rc.12 | OpenRA Playtest 20261026 | Windows x64**

[Windows installer](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.12/Fransbot-1.32.0-rc.12-Windows-SDK-Setup.exe) · [Portable ZIP](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.12/Fransbot-1.32.0-rc.12-Windows-ReadyToRun.zip) · [Release notes and source](https://github.com/f850484/Fransbot-Releases/releases/tag/v1.32.0-rc.12)

### What's new?

RC12 combines the bridge fix and further Ground RAID performance work. Ground armies can avoid repeatedly preparing approaches already disproved by native pathfinding in the current assessment. Fransbot can send an available engineer to repair an observed destroyed legacy bridge if actual native route checks prove it blocks an attack and the approach is safe. It checks the route again after repair. This is not a universal frame-rate fix; late-game pauses remain possible. Modern bridges, guard/wall clearance and new husk behavior are outside RC12.

Balance Iteration still has one separate **BI-bot**, designed for the pinned BI 6.0 development rules rather than reusing the Native personalities. It is an experimental opponent. Supply-truck logistics still need work, and some older BI custom maps are incompatible.

## Play your way

In **Native Red Alert**, choose from ten Fransbot personalities: Balanced, Raid, Fort, Air, Crawler, Duel, Horde, Fleet, Tech and Civil. RC12 retains the legacy bridge repair capability from RC11 and improves Ground RAID performance; the ten personalities otherwise retain their existing tactics. Play alongside them and use Allied Beacons to request SECURE, RAID or SUPPLY from your AI allies.

For **Balance Iteration**, run the optional BI installer and select Balance Iteration in the Skirmish menu. There is only BI-bot in this profile. Native is not changed. The BI 6.0 development snapshot is not the final stable BI release.

FransReplay lets you watch and seek recordings, or use the separate Takeover launcher to take control of an AI player in supported local replays and saves. Multiplayer requires matching releases and profiles. The Fransworld campaign map remains a non-playable preview under Single Player > Missions.

## Installation

1. Install the official [OpenRA Playtest 20261026](https://github.com/OpenRA/OpenRA/releases/tag/playtest-20261026) for Windows x64 and complete its Red Alert content setup.
2. Download the installer and run it, or extract the entire portable ZIP.
3. Open **Play Fransbot** from the Start menu, or run **Play-Fransbot.bat** in the portable folder.

Native works offline after content setup. To use BI, choose **Install Balance Iteration** or run **Install-BI.bat**. Only after your consent, the installer obtains the exact pinned text rules directly from the [Balance Iteration author](https://github.com/tttppp/ora-balance-iteration/tree/9d3d1b8217f7834af92c102a171a98032edac83e). No BI rules, artwork or audio are bundled here. Red Alert game data and fonts come from your existing OpenRA installation. Keep RC9 if you want to open legacy BI 5.10 replays or maps that assume the previous bots.

## Feedback

RC12 is a release candidate. We welcome reports about actual games, performance or installation. Please include the version, rules profile, map, what happened, and the replay/debug log if available. [Report an issue](https://github.com/f850484/OpenRA-Fransbot/issues).

Fransbot is licensed under GPL-3.0-or-later. [Development repository](https://github.com/f850484/OpenRA-Fransbot) · [All releases and corresponding sources](https://github.com/f850484/Fransbot-Releases/releases).

