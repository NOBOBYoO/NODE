<div align="center">
  <a href="https://www.nexusmods.com/fallout4/mods/107925">
    <img src="https://staticdelivery.nexusmods.com/mods/1151/images/107925/107925-1787787810-2113693770.png" alt="NODE — Settlement Network Dashboard" width="820">
  </a>

  <h1>NODE — Settlement Network Dashboard</h1>

  <p>
    <strong>Your whole network of settlements, in one place.</strong><br>
    An in-game dashboard for your Fallout 4 settlements, built around Sim Settlements 2.
  </p>

  <p>
    <a href="https://www.nexusmods.com/fallout4/mods/107925"><img alt="Download on Nexus Mods" src="https://img.shields.io/badge/NEXUS_MODS-DOWNLOAD_NODE-E7A83A?style=for-the-badge&labelColor=030806&logo=nexusmods&logoColor=D8F5D5"></a>
    <a href="https://github.com/NOBOBYoO/NODE/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/NOBOBYoO/NODE?style=for-the-badge&label=LATEST_RELEASE&labelColor=123C30&color=78E89A"></a>
    <a href="https://github.com/NOBOBYoO/NODE/releases"><img alt="Release downloads" src="https://img.shields.io/github/downloads/NOBOBYoO/NODE/total?style=for-the-badge&label=DOWNLOADS&labelColor=123C30&color=2E8F79"></a>
  </p>

  <p>
    <a href="#overview">Overview</a> ·
    <a href="#key-features">Key features</a> ·
    <a href="#nodelite">NODE.LITE</a> ·
    <a href="#sim-settlements-2-integration-disclaimer">SS2 disclaimer</a> ·
    <a href="#requirements">Requirements</a> ·
    <a href="#installation">Installation</a> ·
    <a href="#support-and-troubleshooting">Support</a>
  </p>
</div>

---

## Overview

NODE is an in-game dashboard for your Fallout 4 settlements. Open it from anywhere and your whole network is in front of you: every settlement, every settler and every supply line across the Commonwealth, Far Harbor and Nuka-World, with what each one needs and the tools to look after it.

It's built around Sim Settlements 2, so city plans, plots, leaders and services sit right beside the workshop numbers. But at heart NODE is a settlement tool: a place to see how every settlement is doing, spot the ones that need you, and take care of them without walking from workbench to workbench.

NODE keeps itself up to date while you play and stores its data in your save, so it's ready the moment you load in.

> [!NOTE]
> NODE is still in early development, so malfunctions, errors and bugs are to be expected. Your feedback is always appreciated.

## Key features

### 📡 Scans System

The Scans System is what keeps NODE's information current, and it's built to stay out of your way.

- **Native.** NODE reads your settlements, settlers, plots and Sim Settlements 2 details in its own code, outside the game's script engine, so it adds almost nothing to the script load your other mods depend on.
- **Smooth.** Work is spread over many frames in small steps, so checking even a large network doesn't stall the game.
- **Event-driven.** Building, scrapping or moving objects, power changes, settlers being assigned, added, removed, transferred or killed, supply lines starting or ending, and Sim Settlements 2 changes to plots, city plans, levels and leaders all update that settlement within a second.
- **Always current.** Every settlement is checked in full on a steady rhythm, then its Sim Settlements 2 details a moment later. **Update speed** sets how often:

  | Update speed | NODE open | While playing |
  | --- | --- | --- |
  | **Fastest** (default) | every 5 s | every 30 s |
  | Fast | every 15 s | every minute |
  | Balanced | every 30 s | every 2 minutes |
  | Light | every minute | every 5 minutes |

- **Ready on load.** The dashboard's data is stored with each save, so it opens with that save's settlements straight away and refreshes them in the background.
- **Safe.** If a Sim Settlements 2 update ever changes its scripts in a way NODE can't read, NODE notes it in its log and reads them the slower, older way for that session instead of showing wrong data.
- Works on Old-Gen, Next-Gen and Anniversary Edition.

### 🌐 Network

Every settlement you own, in one list.

- Population, happiness, food, water, power, defense, build budget and city leader, side by side.
- Sort any column in either direction to find the settlements that need attention.
- Network-wide totals at a glance.

### 🏘️ Settlement Overview

One settlement, in full.

- Workshop totals: population, happiness, food, water, power, defense, beds and build budget.
- Sim Settlements 2 city plan and level, city leader and traits.
- Pollution and cleanliness, plots by type, and service coverage (clinic, hospital, sanitation, cemetery, communications, caravan).
- Caravan reach, shared caps, virtual storage and material categories.

**Population.** Every resident who counts toward the settlement's population, including robots, dogs and compatible modded actors, with SPECIAL, type, sickness, and their home, job and hobby (exact building-plan names on Sim Settlements 2 plots). Filters show residents with no home, the unemployed and provisioners. Children are listed with everyone else, and can be given a home or a hobby, never a job or a supply line.

**Settler profile.** Select a resident to open it:

- **Info**: type, settlement, role and bed, with a warning when a settler has no bed or no home.
- **S.P.E.C.I.A.L.** with Skilled, Gifted and Savant ranks.
- **Home**, **Job** and **Hobby**: open the plot, or **Assign** / **Change** from a list of the settlement's plots, grouped by what Sim Settlements 2 allows on each. The list shows Building Class, level, and the stat a hobby plot trains; settlers Sim Settlements 2 won't allow on a plot are greyed out with the stat they're missing. A settler given a new job leaves their old one, just as in the game.
- **Flags**: Commandable, Allow Move, Allow Caravan, and **Keep off supply lines**.
- **Actions**: unassign a bed, job or hobby, **Move to Player**, or **Transfer** to another settlement, with a confirm step and progress until the move is verified.
- A **Status** section with health, vigor, rads and ailments, once Sim Settlements 2's advanced settler functions are unlocked.

**Plots.** Every Sim Settlements 2 plot in the settlement, with type, building plan, owner, occupants, Building Class, size and level. Select one for its **Plot Profile**:

- A preview of the building, its occupants and their status, plan progress, power, operating costs, and benefits and penalties in plain words.
- **Assign / Reassign** a settler, with the best SPECIAL fit listed first and a choice of who to replace on full plots.
- Set the **Upgrade mode**, refresh the plot, or open Sim Settlements 2's own plot menu or building plan selector.

### 🗺️ Network Map

Your settlements on the world map, with their population, status and supply lines.

- The Commonwealth, Far Harbor and Nuka-World each have their own map, linked by travel points once you've visited the region.
- Select a settlement for its key numbers and supply lines: **Pin**, change or remove a line, **Assign provisioner**, **Connect**, or **Set as Capital Settlement**.
- Two layers: **Supply lines** and, once your Empire is unlocked, **SS2 Empire** with your Empire's links and each settlement's role.

**Supply Lines Manager.** Everything for building and keeping a clean supply network, with a preview and a confirmation before anything changes:

- **Plan network** lays out the network from your **Capital Settlement** (Sim Settlements 2's capital city by default, or any settlement you choose), linking each settlement to its nearest neighbour, then finds someone to run each line. **Current** and **Preview** show the network as it is now and as it will be.
  - **Re-plan every line** plans the whole network again; without it, only settlements with no line are connected.
  - **Move spare provisioners where needed** sends unneeded provisioners to settlements that have nobody free.
  - **Link Far Harbor To The Network** and **Link Nuka-World To The Network** choose whether those regions join or keep their own network.
  - A plan takes at most two new provisioners from any one settlement. **Keep job** and **Keep here** keep chosen settlers where they are. Only settlers with **Allow Move** on are moved, and named settlers never are. Lines nobody can run are listed with the reason.
- **Clear lines** takes provisioners off their lines so a network can be planned from scratch, keeping Logistics Station 2 lines, Nuka-World tribute lines, pinned lines and Empire links.
- **Check lines** fixes lines that run but aren't linked, duplicate lines, lines that close a loop, and leftover lines the Pip-Boy still shows.
- **IDEK's Logistics Station 2**: its lines are shown and never touched, and **Ask ILS2 to rebuild** has it rebuild its own. NODE watches its lines, and when they change, sends home provisioners whose lines have become duplicates or close a loop.
- **Settings → Network Map** sets the network style, which settlers may run lines (robots, named settlers, settlers with jobs) and **Auto-maintain**, which connects settlements that lose their line.
- Managing lines needs rank 1 of the **Local Leader** perk, as in the game.

### 🏷️ Settlers Re-Naming System

- Generic settlers get real first and last names. Unnamed **Worker** settlers are included, and **Rename faction and group members** extends it to groups such as the Minutemen and the Nuka-World gangs.
- Named characters, and settlers other mods name through their quests, keep their names.
- With **Nobody's Leaders 3** installed, the names it gives settlers are left alone.
- Each save keeps its own record of names, so turning renaming off restores the right names for that save.

### ⚙️ Settings

- **Open key**: press **Home** to open NODE and **Esc** to close it. The key can be rebound, and holding **N** for 3 seconds opens NODE even if another mod has taken the key. NODE is also in the Prisma Dock on the Esc menu.
- **Interface**: color themes, interface scale, reduced animations, background logo and scan lines, and the **Status Indicator**, a small pill showing NODE's background work.
- **Notifications**: alerts on the status pill, an **Alerts** drawer with recent events, and an on-screen ticker while the dashboard is closed. They cover new settlements, city levels and leaders, plot construction and upgrades, supply lines, attacks and lost settlements, and settlers. Each type can be switched off.
- **Network Map** and **Settlers** options for supply lines and renaming.
- **Scans & Performance**: **Update speed**, **Pause scans**, and extra timing options.
- **Export Data**: **Export now** or **Auto-export on save** writes settlements, settlers, plots and supply lines to JSON and CSV under `Documents/My Games/Fallout4/NODE/export`.
- **Debug**: an optional **Console** page with versions, scan health and a searchable log, and **Report a bug** (see below).

## NODE.LITE

Playing without Sim Settlements 2, or looking for something lighter? **NODE.LITE** is NODE's lightweight edition for vanilla and lightly modded settlements.

| | **NODE** | **NODE.LITE** |
| --- | --- | --- |
| Best for | Sim Settlements 2 settlements | Vanilla and lightly modded settlements |
| Needs | Sim Settlements 2 and Workshop Framework | Neither (Workshop Framework optional) |
| Includes | Everything on this page | The network list, settlement and resident details with the settler profile, the Network Map with supply lines, and settler renaming |
| Leaves out | — | Everything Sim Settlements 2 adds: city plans, leaders, services, plots and Plot Profiles, and the Empire layer |

> [!IMPORTANT]
> Install only one of them: NODE or NODE.LITE.

[![NODE.LITE on Nexus Mods](https://img.shields.io/badge/NODE.LITE-NEXUS_MODS-78E89A?style=for-the-badge&labelColor=123C30)](https://www.nexusmods.com/fallout4/mods/108926)
[![NODE.LITE on GitHub](https://img.shields.io/badge/NODE.LITE-GITHUB-2E8F79?style=for-the-badge&labelColor=030806&logo=github&logoColor=D8F5D5)](https://github.com/NOBOBYoO/NODE-LITE)

## Sim Settlements 2 integration disclaimer

NODE is built around Sim Settlements 2, and I want to be clear about how it uses it.

NODE mostly reads. It shows data Sim Settlements 2 already keeps:

- Plots: their type, building plan, building class, level, occupants, power, costs, and benefits and penalties.
- City plans and levels, and city leaders with their traits.
- Services such as clinics, hospitals, sanitation, cemeteries and communications.
- Caravan reach, shared caps, virtual storage and materials.
- Settler status (health, vigor, rads and ailments) and plot assignments.
- Your Empire: its links, its capital city and each settlement's role.

When you do something from NODE, like assigning a settler to a plot, setting a plot's upgrade mode or opening a plot's menu, it uses the functions Sim Settlements 2 already provides, the same way Sim Settlements 2 does it in game. NODE never changes or replaces any Sim Settlements 2 script or feature.

NODE also shows Sim Settlements 2's own building-class and service icons, so what you see matches what you know from the game.

NODE is not affiliated with or endorsed by the Sim Settlements 2 team. All credit for Sim Settlements 2, its systems and its art goes to kinggath and the Sim Settlements 2 team.

## Requirements

Install each dependency in the version made for your game. Use the Old-Gen, Next-Gen or Anniversary file offered by each dependency's author where it applies.

### 🎮 Fallout 4

[![Supported Fallout 4 versions](https://img.shields.io/badge/FALLOUT_4-1.10.163_%7C_1.10.984_%7C_1.11.191%2B-78E89A?style=for-the-badge&labelColor=123C30&logo=steam&logoColor=D8F5D5)](https://store.steampowered.com/app/377160/Fallout_4/)

Supported versions: **1.10.163** (Old-Gen), **1.10.984** (Next-Gen), and **1.11.191 or newer** (Anniversary Edition).

### 🧩 Fallout 4 Script Extender

[![F4SE requirement](https://img.shields.io/badge/F4SE-MATCH_YOUR_GAME_VERSION-78E89A?style=for-the-badge&labelColor=123C30)](https://f4se.silverlock.org/)

Install the F4SE build made for your exact Fallout 4 version.

### 📚 Address Library for F4SE Plugins

[![Address Library requirement](https://img.shields.io/badge/ADDRESS_LIBRARY-MATCH_YOUR_GAME_VERSION-78E89A?style=for-the-badge&labelColor=123C30)](https://www.nexusmods.com/fallout4/mods/47327)

Choose the Address Library package for your Old-Gen, Next-Gen or Anniversary game.

### 🖥️ PrismaUI F4

[![PrismaUI F4 version](https://img.shields.io/badge/PRISMAUI_F4-2.1.1%2B-E7A83A?style=for-the-badge&labelColor=123C30)](https://www.nexusmods.com/fallout4/mods/105454)

NODE needs **PrismaUI F4 2.1.1 or newer**.

### 🛠️ Workshop Framework

[![Workshop Framework version](https://img.shields.io/badge/WORKSHOP_FRAMEWORK-2.5.0%2B-2E8F79?style=for-the-badge&labelColor=123C30)](https://www.nexusmods.com/fallout4/mods/35004)

Use **Workshop Framework 2.5.0 or newer**, including the author's Old-Gen replacer when your game needs it.

### 🏙️ Sim Settlements 2

[![Sim Settlements 2 version](https://img.shields.io/badge/SIM_SETTLEMENTS_2-3.6.0%2B-2E8F79?style=for-the-badge&labelColor=123C30)](https://www.nexusmods.com/fallout4/mods/47976)

Use **Sim Settlements 2 3.6.0 or newer**. The base installation or the All Chapters Pack both work.

> [!IMPORTANT]
> **`NODE.esp` is required and must be enabled.** It provides the small companion quest NODE uses for Sim Settlements 2 details and settler actions.

Optional: **IDEK's Logistics Station 2** and **Nobody's Leaders 3** are detected automatically when installed.

## Installation

### Mod Organizer 2 or Vortex (recommended)

1. Install the requirements above for your game version.
2. Download NODE from [Nexus Mods](https://www.nexusmods.com/fallout4/mods/107925) or the [GitHub Releases page](https://github.com/NOBOBYoO/NODE/releases).
3. Install the archive with Mod Organizer 2 or Vortex.
4. Make sure **`NODE.esp`** is enabled.
5. Load a save and press **Home** to open NODE.

### Manual installation

1. Install all requirements first.
2. Open the NODE archive and copy its **`Data`** folder into the Fallout 4 folder.
3. Let the NODE files merge into the game's existing **`Data`** folder. Don't create a second `Data\Data` folder.
4. Enable **`NODE.esp`** with a plugin manager.
5. Load a save and press **Home**.

### Updating NODE

Install the new version over the old one and let your mod manager replace the older files.

`NODE.ini` is created on first launch and isn't included in the download, so updating keeps your settings. New settings are added when they're missing.

## Support and troubleshooting

Found a bug? A good report helps me fix it quickly. Please include:

- **NODE's bug report.** Press **Report a bug** (in Settings, or on the Console page), then **Save to file**. It's saved in `Documents\My Games\Fallout4\NODE\reports`, and it already contains your game, F4SE and NODE versions, loaded plugins, key mods, settlement and supply line status, recent scans, your settings and the end of `NODE.log`.
- **The logs.** `NODE.log`, `f4se.log` and `PrismaUI_F4.log` from `Documents\My Games\Fallout4\F4SE`. They're replaced each time the game starts, so copy them before launching again.
- **Your setup.** Your game version (Old-Gen, Next-Gen or Anniversary) and your load order.
- **What happened.** What you did, what you expected, the settlement involved, and the steps to make it happen again. A screenshot helps.

Please report it in the **Bugs** tab of the [NODE Nexus Mods page](https://www.nexusmods.com/fallout4/mods/107925).

Common issues:

- **NODE doesn't open:** check that PrismaUI F4 2.1.1 or newer is installed for your game version.
- **Sim Settlements 2 details are missing:** check that `NODE.esp`, Workshop Framework and Sim Settlements 2 are enabled, and that they match your game version.
- **Hitching on a large save:** turn on **Reduce animations**, or choose a slower **Update speed** under **Settings → Scans & Performance**.

## AI usage disclosure

AI tools are used during NODE's development for automation, debugging, image generation, and implementation support. Design decisions, feature direction, review, testing, and release responsibility remain under the author's supervision.

## Support

Support for continued development is welcome on Ko-fi.

<a href='https://ko-fi.com/Z7Z028MXCC' target='_blank'><img height='36' style='border:0px;height:36px;' src='https://storage.ko-fi.com/cdn/kofi3.png?v=6' border='0' alt='Buy Me a Coffee at ko-fi.com' /></a>

## Credits

- **Workshop Framework** — [kinggath](https://www.nexusmods.com/fallout4/mods/35004)
- **Sim Settlements 2** — [kinggath and the Sim Settlements 2 Team](https://www.nexusmods.com/fallout4/mods/47976)
- **PrismaUI F4** — [StarkMP; Fallout 4 port by NomadsReach / Fallen World](https://www.nexusmods.com/fallout4/mods/105454)
- **Fallout 4 Script Extender (F4SE)** — [Ian Patterson, Stephen Abel, and Brendan Borthwick](https://f4se.silverlock.org/)
- **Address Library for F4SE Plugins** — [meh321](https://www.nexusmods.com/fallout4/mods/47327)

## Repository notice

This public repository holds NODE's release information and the approved downloadable packages. The source code is kept privately and isn't distributed from here.

See [LICENSE](LICENSE) for the terms that apply to NODE's public release files.

---

<div align="center">
  <strong>NODE</strong><br>
  <sub>Your whole network of settlements, in one place.</sub><br><br>
  <a href="https://www.nexusmods.com/fallout4/mods/107925">Nexus Mods</a> ·
  <a href="https://github.com/NOBOBYoO/NODE/releases">Releases</a>
</div>
