# 🐦 Tippet Bird

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**A 3D bird-racing game set in a small town known for its racing birds.**
Pick a bird at the pet store, put a leather racing helmet on it, and race the other boys' birds through blue rings strung across backyards, over picket fences, down the creek and off the top of the mountain. It's all in one HTML file.

![Racing through the rings over the backyard picket fences in the Doghouse Derby](docs/backyard-race.png)

## Quick start

**[▶ Play in your browser](https://kybamboo.github.io/Tippet-Bird/)**, or play offline:

1. Download **`index.html`**. Rename it if you like, for example to `Tippet_Bird.html`.
2. Open it in Chrome, Edge, Firefox or Safari on a desktop or laptop.
3. Click **New game**, buy your first bird at the pet store, and fly.

You don't install anything and you don't need internet. It's one self-contained file (about 1 MB) that makes no network requests, so it works offline.

## How it plays

You play a boy named Kyle (type any name you like). Your house has a bird loft out back. The first trip is to the pet store downtown, where Mr. Abernathy sells 14 kinds of bird. Your first bird is named Jake unless you rename it.

From the loft you can race any bird you own, train it, swap its gear, rename it, or fly out into town. Win races, earn money, buy faster birds and better gear, and work your way up to the Mountain Run.

![The loft: your birds on the perch rail, with stats, gear and actions in the card below](docs/loft.png)

The helmet is how you steer. Flying works like a plane at speed and like a helicopter when you slow down and hold the brake. Flapping hard uses stamina. Each ring you pass gives a little back.

## Races

There are 44 races in 10 leagues. Every race starts whenever you want: pick it from the race board (**Tab**), click its start on the map (**M**), or fly to its blue beacon in town and press **E**.

| League | Races | Prize for 1st | Rivals | Keep-up time |
|---|---|---|---|---|
| Backyard League (Rookie) | 8 | $50–65 | 3 | 10 s |
| Park Circuit | 6 | $120–156 | 4 | 8 s |
| School Yard | 3 | $120–156 | 4 | 8 s |
| Creek Series | 5 | $300–390 | 4 | 7 s |
| Main Street | 5 | $300–390 | 4 | 7 s |
| Rooftops | 4 | $300–390 | 4 | 7 s |
| Water Tower | 3 | $300–390 | 4 | 7 s |
| Gibbs Farm | 3 | $300–390 | 4 | 7 s |
| Cross-Town | 6 | $750–975 | 5 | 6 s |
| Mountain | 1 | $3,900 | 5 | 4 s |

2nd place pays half the prize, 3rd pays 30%, and 4th to 6th get 10–15%.

**Keep up or get pulled.** Once every rival has passed a ring, you have the keep-up time to pass it too, or you're out of the race. Rookie races are forgiving.

**The Mountain Run** starts at the overlook at the top of the mountain, where a classic car is parked at the edge looking down on town. The course follows the road down as it arcs back and forth to town. You can start it with any bird, but you only get 4 seconds of slack. A slow bird won't make it past the first few rings.

![The Mountain Run, chasing the pack down the switchback road](docs/mountain-run.png)

![Creek Skimmer, low over the water with the pack ahead](docs/creek.png)

![The race board, grouped by league with prize, best time and medal](docs/race-board.png)

## Birds

Every bird has five stats from 1 to 10: **Speed** (top speed), **Turning** (how tight it banks), **Stamina** (how long it can flap hard), **Climb**, and **Accel** (how fast it gets going).

| Bird | Price | Speed | Turning | Stamina | Climb | Accel | Notes |
|---|---|---|---|---|---|---|---|
| Rock Pigeon | $60 | 4 | 4 | 5 | 4 | 4 | Steady all-rounder |
| House Sparrow | $80 | 2 | 7 | 4 | 5 | 6 | Turns on a dime, slow on straights |
| Starling | $110 | 4 | 6 | 4 | 4 | 6 | A good second bird |
| Mourning Dove | $150 | 5 | 3 | 6 | 4 | 4 | Fast in a line, wide in turns |
| Crow | $300 | 5 | 5 | 6 | 7 | 5 | Climbs like a kite |
| Racing Homer | $450 | 6 | 4 | 8 | 5 | 5 | Built for distance |
| Barn Swallow | $700 | 6 | 8 | 5 | 4 | 7 | Lives in the turns |
| Blue Jay | $850 | 6 | 6 | 6 | 6 | 6 | Balanced everywhere |
| Tippler | $1,200 | 6 | 5 | 10 | 7 | 5 | Flies sunup to sundown |
| Kestrel | $1,800 | 7 | 8 | 6 | 7 | 7 | Quick everywhere |
| Hummingbird | $2,000 | 4 | 10 | 5 | 9 | 10 | Hovers, hates long straights |
| Common Swift | $3,000 | 9 | 7 | 7 | 5 | 7 | All speed and flow |
| Golden Homer | $4,200 | 8 | 6 | 9 | 6 | 6 | Wins the long ones |
| Peregrine Falcon | $5,500 | 10 | 3 | 6 | 6 | 8 | Fastest in town, turns like a bus |

![The pet store, with every bird on its own perch and a compact card at the bottom](docs/pet-store.png)

## Gear and feed

Gear is bought at **Feed & Supply**. Buy an item once and any of your birds can wear it. Each bird wears one item per slot, set from the loft, and the helmet, goggles, vest and band show on the bird.

| Slot | Items (price) | Helps |
|---|---|---|
| Helmet | Leather (free) · Padded ($120) · Aviator & Goggles ($400) · Champion's ($1,100) | Turning and steering response |
| Vest | Silk ($200) · Streamline ($650) · Pro Aero ($1,600) | Speed |
| Leg band | Copper ($90) · Silver ($300) · Gold ($900) | Stamina |
| Wing care | Feather Oil ($150) · Wing Wax ($500) · Racer's Polish ($1,300) | Climb |

Feed is used up in one race.

| Feed | Price | Effect for the next race |
|---|---|---|
| Seed Mix | $10 | +1 Stamina |
| Sunflower Hearts | $20 | +1 Accel, +0.5 Speed |
| Millet Spray | $25 | +1 Turning |
| Mealworms | $35 | +1.5 Speed, −0.5 Turning |
| Champion Blend | $80 | +1 to everything |

## Training

Press **Train** in the loft. There are five drills, one per stat, each flown solo against the clock.

| Drill | Stat | What it is |
|---|---|---|
| Sprint Straight | Speed | A long line of big rings high over the south side |
| Oak Slalom | Turning | Weave the old oaks in the park |
| Downtown Circuit | Stamina | One long lap above the downtown rooftops |
| Tower Climb | Climb | Two turns up the water tower |
| Stop and Go | Accel | Take the red rings under 15 mph, then get back up to speed |

Medal times are set for each bird from its own stats, so a sparrow and a falcon both have a fair shot at gold. Gold earns 100 XP, silver 65, bronze 40, and finishing earns 15. Each stat can be trained up to **+3** (at 100, 250 and 450 XP).

A drill costs 1 energy. Each bird has 3, and gets one back for every 90 seconds you play.

![The Stop and Go drill on the farm road, with the gold time at the top](docs/training.png)

## Free fly

Fly anywhere in town between races. There are cars and trucks on the roads, people on the sidewalks, dogs in the yards (some of them chase), the water tower, the church steeple, the school, the park and pond, the creek and Gibbs Farm.

- **Blue beacons** start races (the gold one is the Mountain Run). **Green beacons** are shops. **Orange** is home.
- **People with a gold "!"** have odd jobs: deliver letters and pie, find lost bottle caps and marbles, chase crows out of the corn, drop the newspapers.
- **30 golden feathers** are hidden around town, worth $25 each.

## Good to know

- **Your game saves in the browser**, on this computer, in this browser. Clearing site data erases it. **Settings → Erase saved game** starts over.
- **Up and down:** by default **W** dives and **S** climbs, like a plane. Press **I** or use **Settings → Invert up/down** to swap them.
- **If it feels slow,** turn off **Shadows** or drop **Resolution** to Medium or Low in Settings.
- **Sound** starts after your first click (browsers require it). **N** turns it on and off.
- **Embedded previews** (opening the file inside another app instead of a browser tab) may block saving and gamepads. Open it directly in a browser.
- The game uses [three.js](https://threejs.org), which is bundled inside the file.

### Keyboard

| Key | Action |
|---|---|
| W / ↑ | Nose down (dive) |
| S / ↓ | Nose up (climb) |
| A D / ← → | Turn left / right |
| Space | Flap hard (uses stamina) |
| Shift | Brake. Hold it when slow to hover |
| E / Enter | Start a race, go in a shop, take a job |
| R | Back to the last ring (or the town square) |
| Tab | Race board |
| M | Map |
| C | Camera: chase, far, helmet |
| I | Invert up/down |
| H | Controls |
| N | Sound on/off |
| Esc / P | Pause |

### Mouse

Turn on **Mouse steering** in Settings, then click the game to grab the mouse. Move to steer, left button flaps, right button brakes.

### Gamepad

| Control | Action |
|---|---|
| Left stick | Steer |
| A or right trigger | Flap |
| B or left trigger | Brake |
| X | Start / go in / talk |
| Y | Camera |
| LB | Back to the last ring |
| RB | Race board |
| Start | Pause |
| Back / View | Map |

## Credits and license

Created by **Kyle Tucker**.

Released under the [MIT License](LICENSE). You're free to use, copy, change and share it as long as the copyright notice stays with it. three.js is © three.js authors, also MIT.
