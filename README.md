# Fransbot: Rearmed

Fransbot is an experimental computer opponent for OpenRA Red Alert. Fight against it, play alongside it, or take over a game yourself.

## RC14 for Windows

**Version 1.32.0-rc.14 | OpenRA Playtest 20261026 | Windows x64**

[Windows installer](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.14/Fransbot-1.32.0-rc.14-Windows-SDK-Setup.exe) · [Portable ZIP](https://github.com/f850484/Fransbot-Releases/releases/download/v1.32.0-rc.14/Fransbot-1.32.0-rc.14-Windows-ReadyToRun.zip) · [Release notes and source](https://github.com/f850484/Fransbot-Releases/releases/tag/v1.32.0-rc.14)

### What's new?

Engineers sometimes have a clear objective but no legal route to reach it. In RC14, when an observed hostile wall is the obstruction, an existing capture task can temporarily ask an idle compatible unit already within range to attack that particular wall. The engineer then reassesses the route. This is normal native weapon fire, including ordinary projectile and splash behaviour, not a general wall-crushing command. A loaded game cancels the outstanding stale wall attack, protects the reserved unit until release, and restores its previous stance before a new request can be considered. RC13's guarded legacy bridges, wreck recovery and SpecOps save timing are retained. Modern bridge support and distant wall approach are not included.
Balance Iteration still has one separate **BI-bot**, designed for the pinned BI 6.0 development rules rather than reusing the Native personalities. It is an experimental opponent. Supply-truck logistics still need work, and some older BI custom maps are incompatible.

## Play your way

In **Native Red Alert**, choose from ten Fransbot personalities: Balanced, Raid, Fort, Air, Crawler, Duel, Horde, Fleet, Tech and Civil. RC14 retains the Ground RAID performance work from RC12; the ten personalities otherwise keep their existing tactics. Play alongside them and use Allied Beacons to request SECURE, RAID or SUPPLY from your AI allies.

For **Balance Iteration**, run the optional BI installer and select Balance Iteration in the Skirmish menu. There is only BI-bot in this profile. Native is not changed. The BI 6.0 development snapshot is not the final stable BI release.

FransReplay lets you watch and seek recordings, or use the separate Takeover launcher to take control of an AI player in supported local replays and saves. Multiplayer requires matching releases and profiles. The Fransworld campaign map remains a non-playable preview under Single Player > Missions.

## Installation

1. Install the official [OpenRA Playtest 20261026](https://github.com/OpenRA/OpenRA/releases/tag/playtest-20261026) for Windows x64 and complete its Red Alert content setup.
2. Download the installer and run it, or extract the entire portable ZIP.
3. Open **Play Fransbot** from the Start menu, or run **Play-Fransbot.bat** in the portable folder.

Native works offline after content setup. To use BI, choose **Install Balance Iteration** or run **Install-BI.bat**. Only after your consent, the installer obtains the exact pinned text rules directly from the [Balance Iteration author](https://github.com/tttppp/ora-balance-iteration/tree/9d3d1b8217f7834af92c102a171a98032edac83e). No BI rules, artwork or audio are bundled here. Red Alert game data and fonts come from your existing OpenRA installation. Keep RC9 if you want to open legacy BI 5.10 replays or maps that assume the previous bots.

## Feedback

RC14 is a release candidate. We welcome reports about actual games, performance or installation. Please include the version, rules profile, map, what happened, and the replay/debug log if available. [Report an issue](https://github.com/f850484/OpenRA-Fransbot/issues).

Fransbot is licensed under GPL-3.0-or-later. [Development repository](https://github.com/f850484/OpenRA-Fransbot) · [All releases and corresponding sources](https://github.com/f850484/Fransbot-Releases/releases).

