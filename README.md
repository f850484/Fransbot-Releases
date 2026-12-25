# Fransbot: Rearmed

An experimental AI opponent for OpenRA Red Alert. Fransbot tries to play a believable RTS match using ordinary game information and native orders.

## RC15 for Windows

[Download RC15](https://github.com/f850484/Fransbot-Releases/releases/tag/v1.32.0-rc.15) · [Earlier releases](https://github.com/f850484/Fransbot-Releases/releases)

- Native Red Alert now opens directly, with all ten Fransbot personalities: Balanced, Raid, Fort, Air, Crawler, Duel, Horde, Fleet, Tech and Civil. Ordinary skirmish and multiplayer retain their maps, rules and graphics.
- Balance Iteration has been separated into FransBI. RC15 does not install or switch to BI. Keep the matching earlier release for older BI games and replays.
- Fransworld is now an experimental playable campaign. Choose a nation and starting area, fight on a 36-sector map using Native matches, and watch other nations fight their own real battles in the background. Results at the simulation limit are draws. Campaign battles use 5,000 starting cash, explored maps and fog of war; Civil and Duel stay in ordinary skirmish but not the campaign. Campaign maps and special starting units are isolated from the ordinary lobby.

## Installation

1. Install the official [OpenRA Playtest 20261026](https://github.com/OpenRA/OpenRA/releases/tag/playtest-20261026) for Windows x64, then complete its Red Alert game-content setup.
2. Download the installer, or extract the entire portable ZIP.
3. Open **Play Fransbot** from the Start menu or run **Play-Fransbot.bat** from the portable folder.

Native works offline after content setup. Multiplayer requires matching releases. FransReplay supports watching and taking over compatible local replays and saves. No proprietary Red Alert game content or upstream BI assets are bundled here.

RC15 is a prerelease, not a universal compatibility or frame-rate guarantee. See the release notes for the exact validation scope. Report problems with the version, map, circumstances and replay if available at [Issues](https://github.com/f850484/OpenRA-Fransbot/issues).

Fransbot is GPL-3.0-or-later. The corresponding source archive and SHA-256 checksums are provided with each release.
