# Changelog

## [0.11.0] - 2026-12-22

### ✨ Additions

- Added **Satellite** maps for the Commonwealth, Far Harbor and Nuka-World. NODE builds each map once in the background and shows the **Classic** map with a progress bar until it’s ready.
- Added notifications for lost settlements, very low happiness, settler deaths and settlers moving in from another settlement.
- Added a **Terminal screen** effect inspired by Fallout 4's terminals, with curved glass, a soft glow, darker edges and a slow refresh line. It can be turned off under **Settings → Interface**, where each effect also has its own switch.

### 🔄 Changes

- Rebuilt NODE’s entire interface in **RmlUi**, improving overall performance and responsiveness. Settler stat changes, assignments and transfers are now significantly faster.
- Improved the seasonal animations and Easter eggs.
- Settlement updates now start as soon as a save loads, instead of waiting for the first key press.
- Redesigned **Alerts** as **Notifications**. The new panel tags every entry with its settlement, and opening it marks everything as read.
- Redesigned the settlement tag guide on the map. Its tags now match the ones in the settlement info box.
- Supply lines managed by Logistics Station 2 now show a shorter **ILS2** tag, and the notice below them is gone.
- The buttons in the map's settlement info box are now all the same size.
- **Plot Profile** now shows only the plot's type, class and state as tags. The skin is now listed in the building plan info.

### 🗑️ Removals

- NODE no longer uses **PrismaUI F4**. It can be uninstalled if no other mod needs it. NODE no longer appears in the PrismaUI dock.

### 🛠️ Fixes

- Fixed missing notifications for some attacks, including those added by the DLCs.
- Fixed finished plots and upgrades sometimes being reported twice.
- Fixed settlers being reported as unassigned while changing jobs.

### 🌿 Quality of Life

- In **Plot Profile**, grab and drag the **Model Preview** to rotate the building. Automatic rotation resumes on release.
- Plot notifications now have an **Open plot** button that opens the plot's profile.
- The **Population** list now shows building class icons next to plot names, and long names are no longer cut off.
- **Interface scale** can now be typed as a percentage, and a **Default** button resets it.

## [0.10.2] - 2026-12-13

### ✨ Additions

- Added tags to the map info box: **SS2 Capital City**, **NODE Capital**, **Command Post**, **Outpost**, **Vassal**, **Most Populated**, **Needs Food**, **Needs Water**, **Needs Power**, **Needs Defense**, **Needs Beds** and **Unhappy**. **NODE Capital** shows only when the Capital Settlement is not Sim Settlements 2's capital city. **Learn more about settlement tags** on the Network Map explains each one.
- Added **Location** beside the settlement name in **Settlement Overview**. It shows the region the settlement is in, such as the Commonwealth or Far Harbor, with its capital, Command Post, Outpost or Vassal tag.
- Added **Recent Events** to **Settlement Overview**, with the last three alerts for that settlement. **All alerts** opens the full list.
- Added the game time and the local time, each with its date, to the top-left corner.
- Added **Festive animations** to Settings. It turns NODE's holiday decorations and effects on or off, separately from **Reduce animations**.

### 🔄 Changes

- Added better detection and compatibility for settlements added by mods:
  - Settlements from mods installed on an existing save are now found, the same way Workshop Framework and Sim Settlements 2 find them.
  - Settlements whose author set no build limit are now listed.
  - Interior settlements and settlements in a mod's own worldspace now appear on the Network Map and in the Supply Lines Manager.

### 🛠️ Fixes

- Fixed renamed Minutemen settlers getting a new name every time a settlement updated. A settler named once now keeps that name.

### 👊 Special Thanks

Thanks to [eatonm123](https://www.nexusmods.com/profile/eatonm123?gameId=1151) for testing settlements added by mods and reporting Minutemen settlers changing names.

## [0.10.1] - 2026-12-08

### 🌿 Quality of Life

- The City Leader card now shows **No Traits** when the leader has none.

### 🛠️ Fixes

- A background task that failed could run again every frame and freeze the game, for example after crossing into a new area. It now pauses and is reported in the log.
- Fixed settlements never updating, and the game freezing, when the load order contains a broken object left behind by a removed mod. NODE now skips it.
- Fixed notifications never appearing. The on-screen ticker, the **Alerts** drawer and the notification settings were missing from the download.

### 👊 Special Thanks

Thanks to [Kalergi](https://www.nexusmods.com/profile/Kalergi?gameId=1151) for reporting the freeze and testing the fix.

## [0.10.0] - 2026-12-07

### 📡 Scans System

- Reworked the whole scan system. Over 90% of the Papyrus work behind scans now runs natively, which makes scans much faster, improves overall performance, and removes most of the stutter scans used to cause.
- This rework also makes loading a save much faster. Settlement details are ready within seconds instead of minutes.
- Settlements now update as soon as something changes in them: building, settlers, power, supply lines, and Sim Settlements 2 plots and city plans.
- Added **Update speed** to **Settings → Scans & Performance**. **Fastest** (the default) checks every settlement every 5 seconds with NODE open and every 30 seconds while playing. **Fast**, **Balanced** and **Light** check less often.
- Fixed large settlements not being fully read. The old system had a hard cap on how many objects it could read in one settlement; there is no cap now.

### 🚚 Supply Lines Manager

- **Auto-Build Supply Lines** is now the **Supply Lines Manager**, opened from the Network Map header. It has three tools:
  - **Plan network** builds a new network, or improves the current one.
  - **Clear lines** removes supply lines so a network can be planned from scratch. Logistics Station 2 lines, Nuka-World tribute lines, pinned lines and Empire links stay.
  - **Check lines** fixes lines that run but aren't linked, duplicate lines, and leftover lines the Pip-Boy still shows. A badge on the launcher shows how many it found.
- Plan network now lays out the network first, linking each settlement to its nearest neighbour outward from the Capital Settlement, and then finds someone to run each line. The network no longer stretches into long lines across the map.
- Added **Capital Settlement**, the settlement the network grows from. It's Sim Settlements 2's capital city by default. Any settlement can be chosen in Plan network, or with **Set as Capital Settlement** in a settlement's info box. **Network style**'s **Hub** option is now **Capital Settlement**.
- Added Plan network options, each with a **?** that explains it:
  - **Re-plan every line**, which replaces **Optimize network**;
  - **Move spare provisioners where needed**;
  - **Link Far Harbor To The Network** and **Link Nuka-World To The Network**.
- Added **Current** and **Preview** buttons that show the network as it is now, or as it will be after the plan.
- Added **Keep here**, which keeps a provisioner where they live when the plan would move them, like **Keep job**. Only settlers with **Allow Move** on are ever moved, and named settlers never are.
- Added **Pin** to each provisioner's line in a settlement's info box. Plan network, Clear lines and Check lines leave pinned lines as they are.
- A plan now takes at most two new provisioners from any one settlement. A line nobody can run is listed as **nobody free**, with the reason.
- Added a confirmation before changes are applied, listing everything that will change. If something changes in the game while a preview is open, **Apply** becomes **Re-plan**.
- **Check lines** now also finds lines that close a loop, where the two settlements are already joined by other lines, and sends their provisioner home.
- With Logistics Station 2 installed, NODE now watches its lines. When they change, NODE sends home provisioners whose lines duplicate another line or close a loop. Pinned lines stay.
- Fixed Auto-Build being able to put every settler of one settlement on supply lines.
- Fixed the Pip-Boy showing old supply lines NODE no longer listed. Check lines and Clear lines now remove them.

### ✨ Additions

- Added **Supply lines** and **SS2 Empire** layers to the Network Map. The Empire layer appears once the Empire is unlocked, or when Empire links exist.

### 🔄 Changes

- Fallout 4 1.10.163 now runs NODE exactly like newer versions of the game. Every feature works the same on all supported versions.
- Settlements on Fallout 4 1.10.163 now update as quickly as on newer versions, and **Settlements per step** and **Changed settlement delay** in **Settings → Scans & Performance** now apply there too.
- Far Harbor and Nuka-World travel points now show on the Commonwealth map only once the region has been visited.
- The zoom buttons moved to the bottom-right corner of the map.
- The **Caravan Network** card's supply line warning is now a tint on the card with a tooltip, so it no longer pushes the card's content out of view on smaller screens.

### 🗑️ Removals

- Removed the **Totals refresh**, **Full settlement check** and **Sim Settlements 2 details** timing options. **Update speed** replaces them.

### 🛠️ Fixes

- Fixed the plot **construction started** and **upgraded** notifications never appearing.
- Fixed assigning a settler to a plot from NODE leaving them on their previous plot of the same kind, so they could hold two jobs. NODE now frees the old plot the same way Sim Settlements 2 does in game.
- Fixed the buttons at the bottom of a settlement's box on the Network Map cutting their names short. The full names now show, on more than one row when needed.
- Fixed children being offered for job plots. Children can still get a home or a hobby.
- Fixed the **Transfer** list still showing above the settler profile after the profile was closed with the list open.
- The **Caravan Network** card now follows Sim Settlements 2's Resource Complexity setting. On Simple it shows caps and Scrap instead of reading 0 everywhere.
- Fixed the **City Plan** card showing **No City Plan**, or a flickering placeholder, instead of the settlement's city plan.

## [0.9.1] - 2026-11-24

### 🛠️ Fixes

- Fixed **Auto-Build Supply Lines** treating every settler as an animal, so only robots were sent on supply lines. Settlers are now picked following the **Settings > Network Map** choices.
- Fixed the **Settings > Network Map** choices going back to their defaults the next time the game started.

## [0.9.0] - 2026-11-24

### ✨ Additions

- Added **Keep off supply lines** to the settler profile. Auto-Build never sends that settler on a supply line.
- Added **Set as hub** and **Connect** to a settlement's info box on the Network Map.
- Added **Network style**, **Use robots**, **Use named settlers**, **Use settlers with jobs** and **Auto-maintain** under **Settings > Network Map**.
- Added **Link Far Harbor** and **Link Nuka-World** to Auto-Build Supply Lines. Turn a region off to keep it as its own network.
- Added a **Trains** column to the hobby plot list in the settler profile, showing the S.P.E.C.I.A.L. stat each hobby plot trains.
- Added **Building Class** and **Level** columns to the plot list in the settler profile.
- Added **Beds**, **Happiness**, **Food** and **Water** columns to the **Transfer** list.
- Full plots in the settler profile's plot list can now be picked, with a choice of who to replace.
- The settler profile now shows a second job plot when Sim Settlements 2 lists a settler on two plots at once, so the extra one can be opened and freed.

### 🔄 Changes

- Reworked **Auto-Build Supply Lines**. The network grows from a hub like Logistics Station 2's, with one line from each settlement, and follows Logistics Station 2's settings when it is installed.
- **Rebuild all lines** is now **Optimize network**. Lines only move when the network gets clearly shorter.
- Auto-Build now repairs duplicate and unlinked lines before it builds. The preview lists them under **Line repairs**.
- Supply lines left behind when a provisioner dies or leaves are now removed automatically.
- On Fallout 4 1.10.163, settler lists now include people who belong to a settlement but were missing from the list, while that settlement is loaded. Population stays closer to newer versions of the game.
- On Fallout 4 1.10.163, a settlement update that is still running is not started again.
- Settlement updates now follow the same steps on Fallout 4 1.10.163 and on newer versions, so a change to updates applies to both.
- Sim Settlements 2 details now finish the update already running before the next one starts. City plans, plots, and empire info are not started over halfway. A settlement that is not open can keep its last details a little longer.
- The Network table now fills in each settlement as soon as that settlement has been checked. Settlements that are no longer owned are still removed when the check finishes.
- Assign lists now grey out settlers Sim Settlements 2 won't allow on a plot, with the stat they're missing.
- Assigning a plot or confirming a transfer now closes the list straight away. The row being assigned pulses in the profile until Sim Settlements 2 confirms, and the result shows under the action buttons.

### 🌿 Quality of Life

- On Anniversary Edition and next-gen, NODE.log now records how long a full settlement check took to list objects, and how many it listed, so a heavy mod list is easier to see.
- The Auto-Build preview now shows on the map which routes will be added and which will be removed.
- The Assign, plot and Transfer lists now share one look, with a title naming the choice and a search box.
- The settler profile shows Building Class icons before plot names, and the stat a hobby plot trains.

### 🛠️ Fixes

- Fixed the settlement list staying empty on some mod lists after the first settlement is taken.
- Fixed some settlements repeating their details update after a failed attempt.
- Fixed supply lines on the Network Map that could not be removed because the settler had no supply line.
- Fixed the Network Map showing an old list of supply lines on some saves.
- Fixed supply lines on the Network Map vanishing and coming back.
- Fixed the plot list and the Transfer list in the settler profile opening at the same time.
- Fixed the Settlers Re-Naming System giving settlers new names when NODE was opened. Once a settler is renamed, they keep that name.
- Fixed settlers who share a multi-person plot showing **Bed** or nothing instead of their home, job or hobby plot.

## [0.8.1] - 2026-11-15

### ✨ Additions

- Added a fallback: holding N for 3 seconds opens the dashboard, even if the open key is taken by another mod.
- Added a notice when the open key appears to be taken by another mod.

### 🛠️ Fixes

- Fixed notices about broken supply lines or unassigned provisioners firing when the lines were still on the map.
- Fixed the Network Map failing to load the vanilla world map from next-gen texture archives.
- Settlers with Allow Move turned off can no longer be transferred between settlements. Move to Player still works.
- Fixed the settler profile staying open after a verified transfer on Fallout 4 1.10.163.

## [0.8.0] - 2026-11-11

### ✨ Additions

- Added sorting to all nine Network table columns, with ascending and descending order.

### 🔄 Changes

- Replaced immediate settler transfer with a full-width settlement list and a confirm step, matching plot assignment. While a transfer is in progress the settler's profile stays locked, with transferring and verifying status, until the transfer has been confirmed.

- Selecting a settlement now also prioritises refreshing that settlement's settler list, without starving other settlements. Open settler and plot profiles refresh when the selected settlement is updated and again after related actions finish. After a verified transfer, both the source and destination settlement lists refresh from current settlement data.

- The **Auto-Build Supply Lines** preview lists settlers who would leave a job with their current job label, matching the Population Job column, and a **Keep job** control. Protecting a settler recalculates the plan and Confirm runs only that plan. Protected settlers appear under **Keeping jobs** and can be allowed again in the same preview. Leaving and keeping rows show the settler name from the settlement, with the job tag underneath.

- Shortened the conversation interruption notice from 10 seconds to 5 seconds.

### 🌿 Quality of Life

- Redesigned the Caravan Network card around a centred Caps panel and matching resource meters. Virtual Storage and materials use equal-width bars, resource icons and amounts with percentages over the meters.
- Reorganised the City Leader card with a larger name and compact Major Trait, Minor Trait and Weakness rows.
- Reworked the Network table with icon headings, settlement status dots and stacked resource totals, requirements and colour-coded surplus or deficit values.
- Refreshed the sidebar with shorter labels, clearer active-page highlighting and recognisable navigation icons.
- Added Workshop, Pip-Boy and Sim Settlements 2 icons to summary and Settlement overview cards, with service icons reflecting availability.
- Replaced plot-type colour swatches with type-coloured icons in plot filters and overview counts. Plots, Plot Profiles and Population Job now use the original Sim Settlements 2 building-class icons, coloured by plot type. The Assign Settler list shows the same icon and a Building Class column for the settler's current job, for better decision making when assigning NPCs.
- The Plots table columns have been re-ordered, and Building Class Icons and Plot Building Class columns have also been introduced.
- Improved table readability with alternating row shading and clearer selected-row outlines.
- Highlighted sickness and missing homes in the Population table, with healthy settlers shown in green and sickness or no home shown in red.
- Added clear **No City Plan** and **No Leader** states when neither is assigned.

### 🛠️ Fixes

- Fixed sticky table headers so scrolled rows no longer show through the title cells.
- Fixed Assign Settler, settler plot and transfer pickers, and the **Auto-Build Supply Lines** preview so long lists scroll inside the window and Confirm and Back buttons stay visible at any interface scale.
- Fixed settler jobs being counted for residential plots, beds and the City Planner's Desk; multi-person home occupants now get a proper Home entry, and city leaders are not labelled as vendors. Multi-person Home entries no longer flicker between Bed and the residential plan while the roster refreshes. **Auto-Build Supply Lines** no longer recruits Sim Settlements 2 city leaders or treats those exclusions as work to leave, and preview job tags use the same classification as the Population Job column.
- After a verified settler transfer, an open profile for the mover closes cleanly instead of leaving a blank sheet.
- When the destination settlement is not loaded during a transfer, the roster refresh stays queued with a short retry instead of being dropped.
- Preserved known city plans and leaders when Sim Settlements 2 information is temporarily unavailable, preventing false missing-leader alerts and cleared leader names.
- Fixed missed plot completion and upgrade alerts when changes are detected during settlement updates.
- Fixed collapsed Build Budget meters in the Network table.
- Cleaned corrupted characters in theme and settlement selectors, missing table values, Population breakdown separators, dashboard status text and other interface labels, while retaining the population counts.

---

## [0.7.1] - 2026-11-04

### 🛠️ Fixes

- Fixed the cursor getting stuck in the middle of the screen when a conversation started while the dashboard was open. A centred notice now explains that the dashboard can't be used during a conversation, hands control to the conversation and closes the dashboard after a 10-second countdown or with its **Close** button. The dashboard can't be opened during a conversation; trying to open it shows a short on-screen notice instead.
- Fixed **Auto-Build Supply Lines** taking a long time to show its preview with IDEK's Logistics Station 2 installed.
- Removed a stray dot next to the region name on the **Network Map** tabs.

## [0.7.0] - 2026-10-31

### ✨ Additions

- Added the **Network Map** page, showing every owned settlement on the world map (Commonwealth, Far Harbor and Nuka-World) with its population, status and supply lines; selecting one opens an info box with its key stats. Far Harbor and Nuka-World show as travel points on the Commonwealth map once found (and the Commonwealth on theirs), linked to the closest connected settlement; selecting one opens that map.
- Added the **Supply Line Manager** to the Network Map to assign, change and remove supply lines, with broken lines shown until dismissed. Leftover lines (shown on the Pip-Boy with no provisioner) are cleaned up automatically. Managing lines requires rank 1 of the **Local Leader** perk, as in the base game.
- Added **Auto-Build Supply Lines**, a panel that previews planned lines on the map and then builds them. By default it connects settlements that have no line; **Rebuild all lines** removes every line except Logistics Station 2 lines and builds them again. Provisioners are picked from settlers without a job first, then from settlers with base-game jobs, and plot workers are left alone. A summary lists the new lines, where the provisioners come from and any settlement that can't be connected, with the reason, and a separate list names each settler leaving a base-game job.
- Added **IDEK's Logistics Station 2** compatibility: its lines are shown read-only and left untouched, and **Ask ILS2 to rebuild** has it rebuild its own lines while the map follows along. Supply line buttons stay locked until the check for Logistics Station 2 lines is done.
- Added a **Sim Settlements 2 Empire** layer to the Network Map, showing Empire links and each settlement's Empire role once the save has an Empire.
- Added notifications to the status pill, with an **Alerts** drawer holding the last 100 events grouped by day, and an on-screen ticker while the dashboard is closed. They cover new settlements, city level-ups and leaders, plot construction started and finished, plot improvements, supply lines, scans, settlements under attack or lost to an undefended attack, and settlers. Each type can be switched off under **Settings › Notifications**, and alerts follow the selected color theme.
- Added **Report a bug** to the Console page and to Settings. It builds a report with NODE, game and F4SE versions, loaded F4SE plugins, key mods, the current save's settlement and supply line status, the last scans, settings, recent Console lines (debug lines optional) and the end of NODE.log. **Copy** puts the full report on the clipboard and **Save to file** writes a .txt file to Documents/My Games/Fallout4/NODE/reports.
- Added start and finish lines for each settlement scan to the Console, with its duration and settlement count; debug mode also lists each settlement as it is read.

### 🔄 Changes

- Reorganized the **Settings** page into collapsible grouped cards with jump buttons and shorter descriptions. Notification options are hidden while notifications are off.
- Renamed the settler naming options to the **Settlers Re-Naming System** card, with **Rename generic settlers** and **Rename faction and group members**.
- Redesigned the **Console** page. A status column shows NODE, game, F4SE and mod versions, scan health and this session's errors and warnings, with **Report a bug** and **Rescan settlements**. The log can be filtered by level and source, searched and paused, selecting a line shows its details, and repeated messages are folded into one line with a count.
- Changed the dashboard to hide the compass, crosshair and other on-screen elements behind it while it is open.
- Redesigned **Export Data** in Settings: **Export now** and an optional **Auto-export on save** write settlements, settlers, Sim Settlements 2 plots and supply lines to one JSON file and four CSV files, in a new folder per character and time under Documents/My Games/Fallout4/NODE/export. The old debug export after each full scan is removed.

### 🛠️ Fixes

- Fixed thousands of Papyrus errors being logged while Sim Settlements 2 was still setting up its settlements; NODE now waits until it is ready.
- Fixed the **Console** page slowing down once its log was full, and a paused log drifting away from the lines being read.
- Fixed tables, settler profiles, plot badges and highlights staying Pip-Boy green with other color themes.
- Fixed the **Changelog** page being hard to read with the **White** theme.
- Fixed errors showing in the same color as warnings with the **NODE** theme.
- Fixed the **No Home** settlers filter and housing list leaving out human settlers without a bed.

## [0.6.2] - 2026-10-14

### 🛠️ Fixes

- Fixed other mods' hotkeys (such as Place Everywhere) staying disabled on Fallout 4 1.10.163 after the dashboard was opened and closed.

## [0.6.1] - 2026-10-13

### 🔄 Changes

- Changed the open key to also close the dashboard when it is pressed while the dashboard is open. With a hold time set, the key closes it after being held for that time and released.

### 🛠️ Fixes

- Fixed settlements taken or lost on Fallout 4 1.10.163 never being added to or removed from the dashboard after the first list was read.
- Fixed **Pause Scans** on Fallout 4 1.10.163 never showing as paused. The Status Indicator stayed on the interrupted settlement update instead.
- Fixed the Status Indicator on Fallout 4 1.10.163 never showing **Finding settlements** or settlement update problems. On every game version, **Finding settlements** now also says whether it is waiting for the game's workshop list or for an owned workshop.
- Fixed the Status Indicator's wait on a settler change clearing when the first of several queued changes finished or when a plot action reported back, and staying on screen for good when a change stalled.
- Fixed a shorter **Settlement totals** interval on Fallout 4 1.10.163 only taking effect after the update already waiting.

## [0.6.0] - 2026-10-10

### ✨ Additions

- Added a **Plots** tab to each settlement. It lists every Sim Settlements 2 plot with its type, building plan, owner, occupants (current and max), level and size.
- Added the **Plot Profile** window, opened by selecting a plot. It shows the plot's stage model, its occupants and their status, building plan progress, power, operating costs, and its benefits and penalties with readable resource names. When the current stage's model can't be shown, another stage's model is shown instead, or **Model Not Available**. While another settler action is still running, the plot's last known details show right away with a notice. Occupant names open their settler profile, and closing it returns to the plot.
- Added **Assign / Reassign** to the Plot Profile, to pick a settler from the same settlement. The picker shows each settler's current job or home, highlights the SPECIAL stats SS2 uses for that building class, and lists the best fit first. On full plots it offers to replace an occupant, and an owner can be replaced outright or moved down to occupant.
- Added plot actions to the Plot Profile: refresh the plot, set its upgrade mode (settlement default, automatic or manual), and open SS2's plot menu or building plan selector. Demolish and scrap stay in SS2's own menu.
- Added a **Nobody's Leaders 3 compatibility** setting under the Settlers Renaming System. It only appears when Nobody's Leaders 3 is installed, and is on by default. Settlers that Nobody's Leaders 3 names after their settlement, such as Caroline Tenpines, keep those names everywhere, and any of them NODE renamed before get their Nobody's Leaders 3 name back.
- Added plot assignment to the settler profile. Settlers can be assigned to a home, job or hobby plot in their settlement, or moved from the one they have, without opening each plot first. The picker groups plots by the assignments Sim Settlements 2 allows on them, and full plots are listed but can't be picked. A home, job or hobby on a Sim Settlements 2 plot opens that plot's Plot Profile, and closing it returns to the settler.
- Added **Unassign hobby** to the settler profile, so a hobby plot can be freed the same way as a bed or job.
- Added a **Status** section to the settler profile, shown once Sim Settlements 2's advanced settler readings are unlocked: health, rads, vigor rating, and up to three ailments (injuries and diseases).
- Added a **Sim Settlements 2 disclosure** to the About page.

### 🔄 Changes

- Redesigned the settler profile. It now opens as a centered window, laid out like the Plot Profile, instead of the side panel, so everything about a settler is visible at once.
  - SPECIAL, info, assignments, flags and actions now sit side by side instead of in one long column.
  - The header shows the settler's name. An info column lists their type, settlement, role and bed, and flags a missing home or bed.
  - Home, job and hobby each have their own row, with buttons to open or change that plot.
  - Unassign, Move to Player and Transfer moved to an actions column on the right.
- Redesigned the **Scans Update Bar** as the **Status Indicator**, a compact pill at the top of the menu.
  - Settlement updates and Sim Settlements updates now show separately, with the current settlement, step and plots.
  - Selecting the pill opens details with recent activity and any waits on settler moves.
  - It only redraws when something changes, so the menu does less work while it is open.
  - Renamed its Settings toggle to **Status Indicator**.
- Changed native settlement audits and Sim Settlements 2 details to run on separate schedules: native audits every **120 seconds** and SS2 details every **180 seconds** by default, both under **Settings → Systems → Scans System → Advanced**. Full SS2 detail passes also wait while a settler action is running, so they no longer slow down settler changes.
- Changed the native audit setting to **120 seconds** for settings still on the old **30-second** default. This happens once, and custom values are kept.
- Changed settlement scans to skip repeated work, so background updates cost less during play. A changed settlement refreshes on its own instead of the whole list, Sim Settlements readings NODE already has are skipped, and the open settlement's plot details load faster.
- Changed where dashboard data is stored: each save's F4SE co-save, instead of one file per character, written only when the game saves. After loading a save, the dashboard opens right away with that save's own last known settlements, settlers and plots, then refreshes them in the background. Old files in **Data\F4SE\Plugins\NODE\cache** are removed on launch.
- Changed the Settlers Renaming System to keep its record of renamed settlers in each save instead of one file per character, so turning renaming off restores the right names for that save. Settlers who have died or left the game are dropped from the record, and an older save reads its character's old list once.

### 🛠️ Fixes

- Fixed loading an older save briefly showing settlements and settlers from a later point of the same character.
- Fixed the Population list showing **Settler** for settlers that other mods name through quests. Their given names now show.
- Fixed a settler change being dropped without notice when settler options were opened, or another change was made, before it started. Changes now wait in a short queue and report a failure if they can't run.
- Fixed the Settlers Renaming System skipping unnamed settlers called **Worker**, such as the ghouls at The Slog. They are now renamed with **Worker** kept in brackets, like faction settlers.

## [0.5.0] - 2026-09-25

### 🛠️ Fallout 4 1.10.163 Support Changes

> **Fallout 4 1.10.163** is now fully supported.
> Before this update, players on that version, could not load a save with NODE. The following notes represent what has changed to support this game version.
>
> OG is handled on its own internal module, separate from Next-Gen and Anniversary Edition, because some of NODE's systems froze that game version. Some of OG Settlement updates follow a different path than on newer versions, to avoid stalling the game.

- Settlements update one at a time instead of freezing the game shortly after load. The update bar shows the pass, waits **15 seconds**, then reads them again.
- Population Table and Settlers Renaming System only update as people move in or leave settlements.
- The **Caravan Network** card shows how many settlements are linked by provisioner routes, and a note that
- Full caravan resources are not supported on this game version. Shared caps, virtual storage, and material totals stay hidden. Next-gen and Anniversary Edition still show the full resource card.

> The following changes are general NODE changes like any other version:

### 🔄 Changes

- A full settlement read now takes about **3 seconds** while the dashboard is open, and about **10 seconds** while it is closed.
- If Sim Settlements details stop updating, NODE tries them again **30 seconds** later. Those details no longer stay off for the rest of the session. This would happen in cases where the player would stay IDLE in situations where the game timescale is set to 0.

### 🛠️ Fixes

- **Fallout 4 1.10.163** no longer freezes on the main menu when loading a save.
- The NODE badge now properly shows in the Prisma dock.

### 👊 Special Thanks

Thanks to these players for debugging and playtesting this version on Fallout 4 1.10.163:

- [tanmau](https://www.nexusmods.com/profile/tanmau?gameId=1151)
- [DarkZZZ](https://www.nexusmods.com/profile/DarkZZZ)

## [0.4.0] - 2026-09-21

### 🔄 Changes

- NODE now requires **PrismaUI F4 2.1.1**. Update Prisma before updating NODE; older Prisma UI builds are no longer supported.
- On a new game, the Network page now shows that no workshops are owned yet, and that settlement updates only start after a workshop is claimed.
- **Settlements Update Bar** is now **Scans Update Bar**.
- Settings → Systems now includes **Scans System**, with **Scans Update Bar** nested under it to show or hide the bar at the top of the menu.
- **Scans System** now includes an **Advanced** toggle for extra scan settings.
- Sub-settings now sit indented under their parent, including renaming, scans, and console.

### 🛠️ Fixes

- Starting a new game no longer stutters every couple of seconds. NODE was still checking for settlements every 2 seconds even though no workshops were owned yet.
- Turning off **Scans Update Bar** no longer shifts the dashboard up. The bar hides, and the space at the top stays in place.

## [0.3.0] - 2026-09-14

### ✨ Additions

- Introducing the **Settlers Renaming System**: generic settlers named Settler now get a gender-specific first name, and a surname. People in the same settlement may share a surname, so a few of them can feel like family. Unique named people are left alone.
- Added a **Settlers Renaming System** setting, to toggle the system. Turning off the system restores all settlers names to Settler again.
- Minutemen, Nuka-World gangs, and similar workshop groups can also receive names, with the group kept in parentheses. That option can be turned off on its own.
- Settings now include **Interface scale**, so you can make the whole dashboard smaller or larger to fit your screen resolution.
- Settler profiles now include **Unassign bed** and **Unassign job**, so you can free a bed or workplace without moving that person out of the settlement.
- NODE now appears in the **Prisma Dock** on the ESC menu, with the NODE badge, a short description, and a link to the Nexus page.

### 🔄 Changes

- The Console page is now off by default. Turn on **Enable Console** in Debug settings to show it in the sidebar. **Console debug mode** is nested under that setting, for extra diagnostic lines in the in-game console and NODE.log.
- Background settlement updates are gentler: NODE now refreshes settlement numbers every **15 seconds**, waits **0.5 seconds** after a change before updating that settlement's roster, and updates **one settlement at a time**. The full network check is still every **30 seconds**.

### 🌿 QoL Improvements

- Population table now sorts NPCs alphabetically.
- The **Settlements Update** setting is now labeled **Settlements Update Bar**, so it is clearer that it shows or hides the bar at the top of the menu.

## [0.2.0] - 2026-09-04

### 🔄 Changes

- NODE now requires **PrismaUI F4 2.1**. Update Prisma before updating NODE; older Prisma UI builds are no longer supported.
- The dashboard opens, closes, and takes keyboard input with Prisma 2.1. Gamepad controls are not included yet.
- Settlement Updates now shows what kind of refresh is running (totals, recent changes, a full check, or indexing) and how far it has got (for example **7 / 20**), instead of naming each workshop in turn.
- Heavy world checks now run when something actually changed, not on every routine pass, so longer play sessions stay smoother.

### 🛠️ Fixes

- **Fixed:** Greatly reduced hitches caused by background updates and constant updated UI paint
- **Fixed:** NODE now only updates the UI on actual value changes.

## [0.1.1] - 2026-08-31

### ✨ Additions

- Added a **Changelog** page as the last sidebar option.

### 🛠️ Fixes

- **Fixed:** A startup crash that could occur when using NODE with Fallout 4 versions 1.11.191 and 1.11.221.
- **Fixed:** Interface controls could become unreachable or unresponsive at high resolutions, including the Population tab at 4K.
- **Fixed:** The dashboard now maintains reliable input focus when opening or returning to it.
- **Fixed:** The Settlement Updates bar now fills left to right across the whole network instead of jumping to a few of the same settlements.
- **Fixed:** Opening the dashboard no longer wipes an in-progress update, so the bar keeps showing the current settlement.
- **Fixed:** Sim Settlements 2 details no longer hide the Settlement Updates bar while a network pass is running.
- **Fixed:** Loading a save no longer repeats a "character id was not ready" message. Saved settlement data loads once the character is available.

### 🔄 Changes

- Saved settlement data is restored as soon as a save loads, so last session's settlements are already there when the dashboard opens.
- Settlement updates wait until the save has finished loading, so loading a save is lighter.
- Console and log messages are clearer.
- Sim Settlements 2 detail lines appear in the console only when Console Debug is on.

### 🌿 QoL Improvements

- The changelog sits on a dark translucent panel so the text stays readable over the dashboard background.
- NODE now adapts text, controls, tables, navigation, the status panel, and background visuals for compact displays, 1440p, ultrawide, and 4K resolutions.
- Compact displays now reorganize settlement information and provide scrolling where needed to keep the complete population roster accessible.

### 👊 Special Thanks

I want to thank the following users for reporting issues and helping me test this new version:  

- @wysiwyg  
- @DarkZZZ  
- @tanmau

## [0.1.0] - 2026-08-27

- First beta release.
