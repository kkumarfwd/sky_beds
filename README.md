# Sky Beds

A 3D bed-defense game built with [three.js](https://threejs.org/). Guard your bed, bridge across the void, break every other bed and be the last team standing.

**Play:** open `index.html` in a browser, or turn on GitHub Pages for this repository.

## Controls

| Key | Action |
|---|---|
| WASD | Move |
| Space | Jump |
| Shift | Crouch (stops you falling off edges) |
| Click | Use what you hold: sword hits, blocks place, bow shoots |
| Right click | Place a block |
| E | Shop |
| C | Chest |
| 1-7 | Pick a hotbar slot |
| F | Eat a golden apple |
| L | Shift lock on/off |
| V | First / third person |

On a phone: drag the left side to move, drag the right side to look, and use the on-screen buttons.

## Features

- Up to eight teams on floating islands, with iron, gold, diamond and emerald generators
- Shared team generator: when a teammate collects iron or gold from your island's generator, everyone on the team gets the same amount
- Item shop (wool, planks, end stone, swords up to emerald, armor up to emerald, bow and arrows, telepearls, golden apples) and team upgrades
- Bridging with a placement preview, and bots on Easy, Normal or Hard
- **Team Crate** (wooden chest): shared by your whole team, so you can leave items for teammates. Synced in multiplayer.
- **Personal Chest** (purple chest): your own private stash. Nobody else can take from it, and it opens from any purple chest.

## Team upgrades

| Upgrade | Cost | What it does |
|---|---|---|
| Sharpened Swords | 4 diamonds | +1 damage for your team |
| Reinforced Armor I/II | 2 / 4 diamonds | -8% damage taken per level |
| Iron Forge I/II | 2 / 4 diamonds | Your generator spawns faster |
| Heal Pool | 3 diamonds | Your team heals quickly while on your island |
| Miner's Haste I/II | 2 / 4 diamonds | Your team breaks blocks faster |
| Quick Respawn | 3 diamonds | Your team respawns 2 seconds sooner |
| Alarm Trap | 1 diamond | The next enemy to reach your bed is slowed and your team is warned. Buy again after it goes off. |

## Game modes

| Mode | Teams | What's different |
|---|---|---|
| Classic | 1v1v1v1 | The full game. Build up, then break their beds. |
| Duel | 1v1 | Just you and one rival. |
| Duos | 2v2v2v2 | Two per team. |
| Trios | 3v3v3v3 | Three per team. |
| Squads | 4v4v4v4 | Four per team. |
| 3v3v3 | 3v3v3 | Three teams of three. |
| 5v5 | 5v5 | Two teams of five. |
| 8v8 | 8v8 | Two teams of eight. |
| 8-Player Solo | 1v1v1v1v1v1v1v1 | Eight islands, eight players, one winner. |
| Rush | 1v1v1v1 | Stone sword and 64 wool, generators twice as fast, beds break at 5:00. |
| Lucky Blocks | 1v1v1v1 | Yellow ? blocks keep appearing. Loot, or a nasty surprise. |
| One Life | 1v1v1v1 | No beds. Everyone starts geared up. |
| Moon Gravity | 1v1v1v1 | Low gravity: huge jumps and floaty falls. |
| TNT Rain | 1v1v1v1 | Lots of fast TNT keeps falling from the sky. |
| Bow Brawl | 1v1v1v1 | Everyone gets a bow, and arrows refill by themselves. |
| Gold Rush | 1v1v1v1 | Generators run 3x faster and everyone starts with a diamond sword. |

When you host a room, your friends play the mode you pick. Everyone picks a team color in the lobby, and the host can fill empty spots with bots.

## Kits

Win a match (finish first) to earn **bedcoins**, then pick a kit from the menu. Most kits rent for 50 bedcoins (30 days) or are yours forever for 100. TNT Bomber and Grappler cost 75 to rent and 150 to own.

| Kit | What it does |
|---|---|
| Bounty Hunter | Every kill pays 3 gold. Every final kill pays 2 emeralds. |
| Gingerbread Man | Runs faster and sprints away when low. Can buy Gumdrop Bounce Pads (2 emeralds) that launch anyone 10 blocks up. |
| Electra | Right-click (or R) to lightning-dash 5 blocks, zapping enemies in the way. 2 dashes, each recharges in 10 s. |
| TNT Bomber | A portable cannon that fires TNT. Starts the match with 10 TNT; buy more TNT to reload. Keeps the cannon after dying, but not the TNT. |
| Farmer | Throw eggs that hatch baby chickens. They grow up, follow you and peck nearby enemies (up to 4). Buy more eggs in the shop. |
| Ice Mage | Right-click (or R) for Frost Nova: enemies within 6 blocks take 1 heart and are slowed for 4 s. Recharges in 15 s. Can buy Ice Bombs (3 gold) that slow everyone they hit. |
| Shadow Ninja | Double jump: press jump again in the air. Starts every life with 4 throwing stars; buy more in the shop (4 for 2 gold). |
| Grappler | Right-click (or R) to fire a grappling hook. Hook a block to zip to it, or hook an enemy to yank them to you. Recharges in 5 s. Can buy Bridge Orbs (2 gold) that lay a wool path as they fly. |
| Archer | Starts every life with a bow and 8 arrows. Arrows do +1 damage. |
| Builder | Starts every life with 32 wool and places blocks faster. |
| Medic | Heals twice as fast when out of a fight. |
| Miner | Gets 50% more iron and gold from generators. |
| Pyro | Starts every life with a fireball. |

## Play with friends

Press **Create room** and send your friends the 5-character code. They open the same page, type the code and press **Join**. Up to 4 players, one team each; the host presses **Start game**.

On GitHub Pages the game connects players browser-to-browser with [PeerJS](https://peerjs.com/) and its free public server, so there is nothing to host. The host's browser links everyone together, so if the host closes the game the room ends. Some school or work networks block these connections.
