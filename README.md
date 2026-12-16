<p align="center"><img src="media/svg/banner.svg" alt="EliteLeague: League Play Relived" width="100%"></p>

**EliteLeague** brings back Black Ops II **League Play**, the ranked Champions and Moshpit playlists Treyarch ran until December 2015. It runs on the Plutonium T6 client and comes with a desktop companion app in the style of Call of Duty Elite.

The goal is to match the original as closely as possible. The rules come from Treyarch's own League Play config files (`playlists_mp.info`, `leagues.info`). Any value we had to choose ourselves is written down as our decision and never presented as the original.

> Unofficial fan project. Not affiliated with, endorsed by or connected to Activision, Treyarch or Plutonium. Call of Duty, Black Ops and Call of Duty Elite are trademarks of Activision Publishing, Inc.

## In the game

Captured from a real session with the mod loaded. Each clip is 5 seconds long; the animated previews are silent, and each one links to a 5-second MP4 download with the game sound (GitHub does not play videos stored in a repository).

| | |
|:-:|:-:|
| <a href="media/video/01-main-menu.mp4?raw=1"><img src="media/clips/01-main-menu.webp" width="420" alt="Main menu"></a><br>**Main menu**<br>[⬇ MP4 with sound](media/video/01-main-menu.mp4?raw=1) | <a href="media/video/02-league-play.mp4?raw=1"><img src="media/clips/02-league-play.webp" width="420" alt="League Play lobby"></a><br>**League Play lobby**<br>[⬇ MP4 with sound](media/video/02-league-play.mp4?raw=1) |
| <a href="media/video/03-series-rules.mp4?raw=1"><img src="media/clips/03-series-rules.webp" width="420" alt="Series rules"></a><br>**Series rules: what Champions bans**<br>[⬇ MP4 with sound](media/video/03-series-rules.mp4?raw=1) | <a href="media/video/04-create-a-class.mp4?raw=1"><img src="media/clips/04-create-a-class.webp" width="420" alt="Create a Class"></a><br>**Create a Class with League bans marked**<br>[⬇ MP4 with sound](media/video/04-create-a-class.mp4?raw=1) |
| <a href="media/video/05-scorestreaks.mp4?raw=1"><img src="media/clips/05-scorestreaks.webp" width="420" alt="Scorestreaks"></a><br>**Scorestreaks**<br>[⬇ MP4 with sound](media/video/05-scorestreaks.mp4?raw=1) | <a href="media/video/06-barracks.mp4?raw=1"><img src="media/clips/06-barracks.webp" width="420" alt="Barracks"></a><br>**Barracks and player card**<br>[⬇ MP4 with sound](media/video/06-barracks.mp4?raw=1) |
| <a href="media/video/07-search-lobby.mp4?raw=1"><img src="media/clips/07-search-lobby.webp" width="420" alt="Search lobby"></a><br>**Search lobby filling up**<br>[⬇ MP4 with sound](media/video/07-search-lobby.mp4?raw=1) | <a href="media/video/08-map-vote.mp4?raw=1"><img src="media/clips/08-map-vote.webp" width="420" alt="Map vote"></a><br>**Next map vote**<br>[⬇ MP4 with sound](media/video/08-map-vote.mp4?raw=1) |

The players marked **AI** in the lobby are invented bots that fill your local league. Every bot is always labelled AI, and bots never count on a shared ladder.

## How it fits together

<img src="media/svg/how-it-works.svg" alt="How the game mod, server rulesets, match feed, ranking engine and companion app connect" width="100%">

## Two series

<img src="media/svg/series.svg" alt="Champions 4v4 and Moshpit 6v6 rules" width="100%">

<img src="media/svg/divisions.svg" alt="Placement then Iron, Bronze, Silver, Gold, Platinum, Master" width="100%">

## The companion app

<img src="media/svg/launcher.svg" alt="The eleven modules of the companion app" width="100%">

| | |
|:-:|:-:|
| <img src="media/launcher/hq.png" width="420" alt="HQ"><br>**HQ** | <img src="media/launcher/combat-record.png" width="420" alt="Combat Record"><br>**Combat Record** |
| <img src="media/launcher/recent-matches.png" width="420" alt="Recent Matches"><br>**Recent Matches** | <img src="media/launcher/league.png" width="420" alt="League Play: divisions and ladder"><br>**League Play: divisions and ladder** |
| <img src="media/launcher/profile.png" width="420" alt="Player Profile"><br>**Player Profile** | <img src="media/launcher/armoury.png" width="420" alt="Armoury: the game's own weapon data"><br>**Armoury: the game's own weapon data** |
| <img src="media/launcher/challenges.png" width="420" alt="Challenges with their calling cards"><br>**Challenges with their calling cards** | <img src="media/launcher/create-a-class.png" width="420" alt="Create a Class planner"><br>**Create a Class planner** |

*Screenshots from the app's browser preview with its demo league (seed 2015): generated numbers, labelled DEMO DATA in the app. Players marked AI are the invented bots.*

## Status

| Part | State |
|---|---|
| Game mod: League Play menus, search lobby, series rules, Barracks, player card | Running in game (clips above) |
| Ranking engine: placement, divisions, ladder points, seasons | Built and tested (Rust, with a Node reference copy) |
| Companion app: all 11 modules | Built and tested; in daily use |
| Challenge progress and rank from the game | Built; waiting for the first in-game report |
| Dedicated-server rulesets and live match feed | Built; not yet run in a full League match |

## Credits

- League Play page background: Tarantula Nebula (NIRCam, weic2212a) by ESA/Webb, NASA & CSA, STScI and the Webb ERO Production Team, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Earth: NASA Earth Observatory, Black Marble 2016 (Suomi NPP VIIRS), public domain.
- Moon photo and main-menu soldier artwork: supplied by the project owner, original source unknown.
- Game footage, menus, weapon, emblem and calling-card art: Activision / Treyarch, shown here for illustration only.
- Plutonium T6 by the Plutonium team.

This repository is a showcase: it holds the clips, screenshots and diagrams only. It contains no game files and no extracted game assets.
