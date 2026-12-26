<p align="center"><img src="images/logo.svg" width="112" alt="Totemescu logo"></p>

<h1 align="center">Totemescu</h1>

<p align="center">A free Windows companion for Path of Exile 2. It follows your build and tells you what to do next.</p>

<p align="center">
  <a href="https://github.com/Twnk3s/totemescu/releases/latest"><b>Download for Windows</b></a> · <a href="README.ro.md">Română</a>
</p>

<p align="center"><a href="https://github.com/Twnk3s/totemescu/releases/latest"><img src="https://img.shields.io/github/v/release/Twnk3s/totemescu?label=version&color=ff9d3c&labelColor=1a1f2b" alt="Latest version"></a></p>

<p align="center"><img src="images/demo.gif" width="860" alt="Copying boots with Ctrl+C, the build grade going up, the gear plan, and the passive tree moving to the next point"></p>

<p align="center"><sub>Recorded with a sample character.</sub></p>

## What it does

- **Item check.** Press Ctrl+C on an item in game. The answer appears next to your mouse: equip it or not, compared with what you wear.
- **Next passive.** The passive tree shows the next point to take and moves on when you take it in game.
- **Gear plan.** What to look for on every slot, now and later, with a build grade from F to SSS+.
- **Gems.** Press Ctrl+C on an Uncut Gem and it tells you what to cut.
- **Any build.** It comes with a Warrior plan and can follow any `.build` file, for any class. It also links to guides for strong builds.
- **Class road.** What to use at every level, from level 1 to the final build, for every class.
- **Boss preparation.** What each campaign boss does, what to avoid, and whether your gear is ready.
- **Beginner mode.** The next step through the campaign and endgame maps, including Atlas points.
- **Journal.** Time in each act, where you died and how you leveled, ready to share as a picture.

| Gear plan | Passives |
| --- | --- |
| <img src="images/items.png" alt="Gear plan: build grade and the next good item for each slot"> | <img src="images/passives.png" alt="Passive tree with the next point highlighted"> |
| **Character** | **Gems** |
| <img src="images/character.png" alt="Character page: gear, resistances and what to do next"> | <img src="images/gems.png" alt="Gems page: what to cut from an Uncut Gem"> |

## Install

1. Download `Totemescu-Setup` from the [latest release](https://github.com/Twnk3s/totemescu/releases/latest) and run it. It does not need admin rights.
2. Start Path of Exile 2. Totemescu opens with the game, and **F9** shows or hides it.
3. Press Ctrl+C on each item you wear, so the app knows your gear.

The installer is not signed, so Windows may show a warning before it runs. Only download it from this page.

The app checks this page for updates and installs them by itself. You can switch between English and Romanian in Settings.

## What it reads

- the game's log file, `Client.txt`
- `.build` files from the game's BuildPlanner folder and from Downloads
- the item text you copy with Ctrl+C

It does not read the game's memory, does not change game files and never presses keys or moves the mouse for you.

## Problems and ideas

Open an [issue](https://github.com/Twnk3s/totemescu/issues). For a wrong item answer, paste the item text you copied.

## Legal

This product isn't affiliated with or endorsed by Grinding Gear Games in any way. Item, gem and passive images belong to Grinding Gear Games.

Licenses of the components used are in [LICENTE.txt](LICENTE.txt).
