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
    <a href="#support-and-troubleshooting">Support</a> ·
    <a href="#credits">Credits</a>
  </p>
</div>

---

## Overview

NODE brings your settlements, settlers and supply lines together in one dashboard. Sort the network to find a settlement short on food, open its plots and assign a farmer without traveling to the workbench.

Sim Settlements 2 city plans, leaders, plots and services appear alongside workshop totals. NODE stores the last known details with each save and refreshes them in the background as you play.

> [!NOTE]
> NODE is still in early development, so malfunctions, errors and bugs are to be expected. Your feedback is always appreciated.

## Key features

### 📡 Scans System

NODE spreads scans across frames. When a settler moves, a plot changes or a supply line opens, NODE can refresh just the affected settlement. It also checks the entire network on a schedule.

- **Update speed** controls the interval between full checks.

  | Update speed | NODE open | While playing |
  | --- | --- | --- |
  | **Fastest** (default) | every 5 s | every 30 s |
  | Fast | every 15 s | every minute |
  | Balanced | every 30 s | every 2 minutes |
  | Light | every minute | every 5 minutes |

- **Ready on load.** The dashboard's data is stored with each save, so it opens with that save's settlements straight away and refreshes them in the background.
- If NODE can't read a changed Sim Settlements 2 script directly, it logs the issue and uses the script bridge for that session.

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

**Settler profile.** Select a resident to see their details and manage assignments.

- **Info** shows the settler's type, settlement, role, bed and home. A warning highlights a missing bed or home.
- **S.P.E.C.I.A.L.** shows each stat and highlights Skilled (5+), Gifted (8+) and Savant (10) ranks.
- **Home**, **Job** and **Hobby** show the current assignments. Use **Open plot** to inspect a building or **Assign** to choose a plot. The list includes the building class, level, occupancy and owner.
- Under **Flags**, toggle **Commandable**, **Allow Move**, **Allow Caravan** or **Keep off supply lines**.
- Unassign a bed, job or hobby, bring the settler to you with **Move to Player**, or **Transfer** them to another settlement. A transfer requires **Allow Move**. Select a destination and confirm to start the move.
- A **Status** section with health, vigor, rads and ailments, once Sim Settlements 2's advanced settler functions are unlocked.

**Plots.** Browse the settlement's plots by type, building plan, owner, occupants, building class, size and level. Select a plot to open its **Plot Profile**.

- The **Model Preview** shows a rotating 3D model of the building with available textures. Drag left or right to turn it by hand. Release to resume rotation from that angle. **Reduce animations** turns off automatic rotation and keeps dragging available.
- If the current stage has no usable model, NODE tries another stage and labels it. The rest of the profile stays available even when no model can be shown.
- Select an occupant to open their settler profile. **Back to plot** returns to the building. If you started in a settler's profile, use **Back to settler** to return there.
- Check the building's occupants, progress, power, operating costs, benefits and penalties.
- **Assign / Reassign** lists the best fit for the plot first, then by name, alongside each settler's current job and S.P.E.C.I.A.L. stats. If the plot is full, choose which occupant to replace.
- Set the **Upgrade mode**, refresh the plot, or open Sim Settlements 2's own plot menu or building plan selector.

### 🗺️ Network Map

Your settlements on the world map, with their population, status and supply lines.

- Choose **Satellite** or **Classic** under **Settings → Network Map → Map style**. Satellite is the default.
- NODE starts building missing satellite maps as soon as Fallout 4 reaches the main menu, in the background and from the installed game files. The **Classic** map stays usable with a progress bar until each region is ready.
- Each Fallout 4 installation builds its own maps and reuses them across saves and game sessions. The terrain is fixed, so buildings you place in a save won't appear in the imagery. Settlement markers, population and supply lines still update as you play.
- Far Harbor and Nuka-World appear after you visit them with the corresponding DLC installed.
- Select a settlement to see its tags, resources and provisioners. Pin, change or remove a line, assign a provisioner, connect an isolated settlement or choose a capital.
- Switch between **Supply lines** and **SS2 Empire** to see trade routes or Empire links and roles once the Empire is unlocked.

**Supply Lines Manager.** Review the proposed changes before confirming.

- **Plan network** lays out the network from your **Capital Settlement** (Sim Settlements 2's capital city by default, or any settlement you choose), linking each settlement to its nearest neighbour, then finds someone to run each line. **Current** and **Preview** show the network as it is now and as it will be.
  - By default, NODE connects only settlements without a line. Select **Re-plan every line** to review the whole network.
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

- Press **Home** to open NODE and **Esc** to close it. Change the key or set a hold time under **Settings → General**. If another mod takes the key, hold **N** for 3 seconds.
- Under **Settings → Interface**, choose a color theme, drag the scale slider or enter a percentage, and adjust the **terminal screen effect**, background logo, scan lines and status indicator. **Festive animations** controls seasonal effects based on the PC's local date. **Reduce animations** limits motion across the dashboard.

- **Notifications**: messages on the status pill, a **Notifications** panel with recent events tagged by settlement, and an on-screen ticker while the dashboard is closed. They cover new and lost settlements, city levels, leaders, very low happiness, settler deaths, plot construction and improvements, supply lines, scans, attacks, and settlers. Each group can be switched off.
- **Network Map** and **Settlers** options for supply lines and renaming.
- **Scans & Performance**: **Update speed**, **Pause scans**, and extra timing options.
- **Export Data**: **Export now** or **Auto-export on save** writes settlements, settlers, plots and supply lines to JSON and CSV under `Documents/My Games/Fallout4/NODE/export`.
- **Debug**: an optional **Console** page with versions, scan health and a searchable log, and **Report a bug** (see below).

## NODE.LITE

Playing without Sim Settlements 2, or looking for something lighter? **NODE.LITE** is NODE's lightweight edition for vanilla and lightly modded settlements.

| | **NODE** | **NODE.LITE** |
| --- | --- | --- |
| Best for | Sim Settlements 2 settlements | Vanilla and lightly modded settlements |
| Workshop and SS2 requirements | Sim Settlements 2 and Workshop Framework | Neither (Workshop Framework optional) |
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

Starting with **NODE 0.11.0**, the package includes **RmlUi** for the dashboard and **NODEAtlas** for satellite maps. Both run automatically. No separate interface mod or map download is needed.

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
5. Launch Fallout 4 through F4SE, load a save and press **Home** to open NODE.

### Manual installation

1. Install all requirements first.
2. Open the NODE archive and copy its **`Data`** folder into the Fallout 4 folder.
3. Let the NODE files merge into the game's existing **`Data`** folder. Don't create a second `Data\Data` folder.
4. Enable **`NODE.esp`** with a plugin manager.
5. Launch Fallout 4 through F4SE, load a save and press **Home**.

### Updating NODE

Install the new version over the old one and let your mod manager replace the older files.

`NODE.ini` is created on first launch and isn't included in the download, so updating keeps your settings. New settings are added when they're missing.

## Support and troubleshooting

Found a bug? A good report helps me fix it quickly. Please include:

- **NODE's bug report.** Press **Report a bug** (in Settings, or on the Console page), then **Save to file**. It's saved in `Documents\My Games\Fallout4\NODE\reports`, and it already contains your game, F4SE and NODE versions, loaded plugins, key mods, settlement and supply line status, recent scans, your settings and the end of `NODE.log`.
- Copy `NODE.log` and `f4se.log` from `Documents\My Games\Fallout4\F4SE` before starting the game again.
- **Your setup.** Your game version (Old-Gen, Next-Gen or Anniversary) and your load order.
- **What happened.** What you did, what you expected, the settlement involved, and the steps to make it happen again. A screenshot helps.

Please report it in the **Bugs** tab of the [NODE Nexus Mods page](https://www.nexusmods.com/fallout4/mods/107925).

Common issues:

- **NODE won't open?** Launch Fallout 4 through F4SE and check that F4SE and Address Library match the game version. Try holding **N** for 3 seconds. If the dashboard still won't open, check that `Data\F4SE\Plugins\NODE.dll` and `Data\F4SE\Plugins\NODE\ui\Node.rml` are both installed.
- **Satellite unavailable?** The Classic map still works. Check that the mod manager installed `Data\F4SE\Plugins\NODE\NODEAtlas.exe` and that Windows can write to `Data\F4SE\NODE\SatelliteMap`. The completed cache takes about 106 MiB per region, or 319 MiB for all three.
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
- **Fallout 4 Script Extender (F4SE)** — [Ian Patterson, Stephen Abel, and Brendan Borthwick](https://f4se.silverlock.org/)
- **Address Library for F4SE Plugins** — [meh321](https://www.nexusmods.com/fallout4/mods/47327)

- [CommonLibF4 AV](https://github.com/LucaDotGit/CommonLibF4) — LucaDotGit, Ryan McKenzie, alandtse and contributors
- [RmlUi 6.3](https://github.com/mikke89/RmlUi) — the RmlUi Team and contributors, CodePoint Ltd and Shift Technology Ltd
- [FreeType](https://freetype.org/) — the FreeType Team
- [robin_hood](https://github.com/martinus/robin-hood-hashing) — Martin Ankerl
- [itlib](https://github.com/iboB/itlib) — Chobolabs Inc. and Borislav Stanimirov
- [JSON for Modern C++](https://github.com/nlohmann/json) — Niels Lohmann and contributors
- Satellite maps use [fo76utils](https://github.com/fo76utils/fo76utils), [bc7enc](https://github.com/richgel999/bc7enc) by Richard Geldreich, Jr., and detex by Harm Hanemaaijer.

NODE is based in part on the work of the FreeType Team. Select the NODE version in the bottom-left corner of the dashboard to open **About**, then expand a notice under **Third-party licenses**. The notices are also in `Data\F4SE\Plugins\NODE\licenses`.

## Repository notice

This public repository holds NODE's release information and the approved downloadable packages. The source code is kept privately and isn't distributed from here.

See [LICENSE](LICENSE) for the terms covering NODE's original work. Third-party components retain their own licenses.

---

<div align="center">
  <strong>NODE</strong><br>
  <sub>Your whole network of settlements, in one place.</sub><br><br>
  <a href="https://www.nexusmods.com/fallout4/mods/107925">Nexus Mods</a> ·
  <a href="https://github.com/NOBOBYoO/NODE/releases">Releases</a>
</div>
