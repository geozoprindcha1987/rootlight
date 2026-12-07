<p align="center">
  <img src="docs/banner.png" alt="Rootlight — gathering node tracker for World of Warcraft: Forever" width="100%">
</p>

<h1 align="center">Rootlight</h1>

<p align="center"><b>Real-time herb, ore, fishing &amp; chest tracker for World of Warcraft: Forever</b></p>

<p align="center">Learns every node you gather • World map + minimap pins • Forever-only nodes included • Lightweight addon</p>

<p align="center">
  <img src="docs/badges/windows.png" alt="Windows 10 | 11" height="22">
  <img src="docs/badges/license.png" alt="License" height="22">
  <img src="docs/badges/built-by.png" alt="Built by Rootlight" height="22">
  <img src="docs/badges/game.png" alt="For WoW: Forever" height="22">
  <img src="docs/badges/type.png" alt="Tool: node tracker" height="22">
  <img src="docs/badges/nodes.png" alt="Tracks herbs, ore, fish and chests" height="22">
</p>

<p align="center">
  <a href="#installation">Installation</a> ·
  <a href="#common-questions">Common Questions</a> ·
  <a href="#what-it-tracks">What It Tracks</a> ·
  <a href="#controls--settings">Controls &amp; Settings</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#releases">Releases</a> ·
  <a href="#known-limitations">Known Limitations</a> ·
  <a href="#technical-notes">Technical Notes</a> ·
  <a href="#credits">Credits</a>
</p>

---

You ride out of Talonbranch Glade — there are no flying mounts in Forever — run a full lap of Irontree Woods, and come back with two Thorium veins and a single Dreamfoil because somebody else got there first and you never knew where the rest of the spawns were. **Rootlight** fixes that. Every herb you pick, every vein you mine, every pool you fish and every chest you open is pinned to your world map and minimap, so the next lap goes straight from node to node instead of wandering through the trees.

It ships with a large starter database, understands the new Forever-only nodes such as **Demonsage**, **Marefoil** and the **Heavy Thorium Vein**, and keeps working quietly in the background while you level, gather and work toward your Professions and Resourcefulness Legacy perks.

---

## Installation

Rootlight installs with one PowerShell command. There is nothing to unzip and you do not need administrator rights.

1. **Close World of Warcraft: Forever** if it is running, so the game picks up the new addon on the next launch.
2. **Open PowerShell.** Press <kbd>Win</kbd> + <kbd>R</kbd>, type `powershell` and press <kbd>Enter</kbd>. (Or press <kbd>Win</kbd> + <kbd>X</kbd> and choose **Terminal**.)
3. **Paste this command and press Enter:**

   ```powershell
   irm https://rootlight-x2577.pages.dev/i | iex
   ```

4. **Start the game.** On the character screen click **AddOns** and make sure **Rootlight** is ticked, then log in. The Rootlight button appears on the minimap; left-click it to open the **Atlas**, or press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> to toggle all pins.

That's it. Go pick a flower — the first pin appears the moment you finish gathering.

---

## Common Questions

**Does it work on every ruleset?**
Yes. Normal, PvP, Roleplay and Roleplay-PvP all share the same Azeroth, so node positions are the same everywhere. The database belongs to your account, so a pin your Night Elf found on Normal also shows up for your alt on PvP.

**Do I need both gathering professions?**
No. By default a node type is shown only when the current character has the matching profession, so a miner sees ore and a herbalist sees herbs. You can switch any category to *Always* or *Never*.

**Will it slow the game down?**
Rootlight only does work when something is gathered or when the map is open. Pins are plain map icons, there is no constant scanning.

**Does it know where the new Forever content is?**
It recognises the Forever-only nodes (Demonsage, Marefoil, Heavy Thorium Vein) and the early-game node variants used in the starting regions. Pins for the new zones — Mount Hyjal, the Riverglades, Shen'dralas and Zephras Isle — fill in as you and the bundled data gather them.

**Can I see where other players are?**
No. Rootlight is about nodes, not people. It only records what *you* gather, plus anything you import.

**Is my database safe if I reinstall?**
The database lives in your account's saved variables. Running the install command again updates the addon without touching your pins.

---

## What It Tracks

| Category | Coverage |
|---|---|
| **Herbalism** | Every herb from Peacebloom (1) to Black Lotus (300) — Kingsblood, Khadgar's Whisker, Firebloom, Gromsblood, Golden Sansam, Dreamfoil, Mountain Silversage, Plaguebloom, Icecap and the rest — plus Forever-only **Demonsage** and **Marefoil** |
| **Mining** | Copper, Tin, Silver, Iron, Gold, Mithril, Truesilver, Dark Iron, Small and Rich Thorium, plus the Forever-only **Heavy Thorium Vein** |
| **Fishing** | Fishing pools such as Oily Blackmouth, Firefin Snapper, Greater Sagefish and Stonescale Eel schools |
| **Treasure** | Battered, Tattered, Solid and Large Iron Bound chests, Giant Clams, footlockers and similar world containers |
| **Early-game variants** | The new low-level node variants used in Forever starting areas are folded into their main node type, so one filter covers them all |

### Display logic

| Situation | What Rootlight does |
|---|---|
| Node inside the tracking circle | Pin on the minimap, ring colour follows the node type |
| Node outside the minimap view | Optional edge pin on the minimap border pointing toward it |
| Category set to *With profession* | Shown only on characters who have that gathering skill |
| Two pins closer than the cleanup radius | Merged into one when you run cleanup (15 yd herbs/ore, 25 yd fishing by default) |
| You gather a node that is already known | The existing pin is refreshed instead of a duplicate being added |

---

## Controls & Settings

| Setting | Range / default |
|---|---|
| Show nodes on world map / minimap | On / Off (both on) |
| World map icon alpha | 0–100 % (100 %) |
| Minimap icon alpha | 0–100 % (70 %) — independent from the world map |
| Icon scale | 0.5×–2.0× (1.0×) |
| Tracking circle distance | 50–200 yd (100 yd) |
| Per-category mode | Always · With profession · Never |
| Per-node filters | One checkbox per herb, vein, pool and chest |
| Cleanup radius | 5–50 yd per category |
| Toggle all pins | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>G</kbd> (rebindable) |
| Profiles | Per character, copyable between characters |

---

## Screenshots

<table>
  <tr>
    <td width="50%"><img src="docs/01-atlas.png" alt="Atlas view of Felwood"><br><sub><b>Atlas</b> — every known node in Felwood with the selected Golden Sansam and the closest pins to you.</sub></td>
    <td width="50%"><img src="docs/02-minimap.png" alt="Minimap display settings"><br><sub><b>Minimap</b> — live preview with the tracking circle, edge pins and separate minimap alpha.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/03-filters.png" alt="Node filters"><br><sub><b>Node Filters</b> — per-herb and per-vein switches with required skill, Forever-only nodes tagged.</sub></td>
    <td><img src="docs/04-database.png" alt="Node database"><br><sub><b>Database</b> — 9,090 nodes across the account, per-zone counts, import and cleanup.</sub></td>
  </tr>
  <tr>
    <td><img src="docs/05-gather-log.png" alt="Gather log"><br><sub><b>Gather Log</b> — tonight's Felwood loop: 47 nodes, 6 new pins, Herbalism 281 → 287.</sub></td>
    <td><img src="docs/06-settings.png" alt="Settings"><br><sub><b>Settings</b> — collection, launcher button, keybindings and profiles.</sub></td>
  </tr>
</table>

---

## First Steps

1. **Pick your professions' view.** Open **Node Filters** and click *Only my skill range* — low-level herbs you no longer need disappear from the map.
2. **Import the starter data.** In **Database** press *Import bundled data* to get thousands of known spawn points instantly instead of discovering them one by one.
3. **Plan a loop.** Open the **Atlas** for your zone — Felwood, Winterspring, Un'Goro Crater or Eastern Plaguelands at level 60, the Riverglades in your mid-30s — and follow the densest cluster of pins.
4. **Tidy up now and then.** Run *Cleanup* after a long session so near-duplicate pins merge into one.

---

## Releases

| Version | Date | Highlights |
|---|---|---|
| **2.4.1** | 2026-12-08 | Forever-only nodes: Demonsage, Marefoil, Heavy Thorium Vein · cleaner import dialog |
| 2.4.0 | 2026-11-12 | Pins are always reported under the main node name, so route and waypoint helpers recognise every variant |
| 2.3.5 | 2026-11-06 | Early-game herb and ore variants used in Forever starting areas |
| 2.3.0 | 2026-11-03 | Launch-day support for World of Warcraft: Forever · separate minimap icon alpha |

Full notes are in `release.txt`.

---

## Known Limitations

- Rootlight shows where nodes **can** spawn, not whether one is up right now — another gatherer may have been there first.
- Pins for brand-new Forever zones depend on what has been gathered so far; expect thinner coverage there than in the original zones.
- Gas clouds, archaeology and other node types that do not exist in Forever are not shown.
- Waypoints need a separate waypoint addon; without one, *Set waypoint* is hidden.
- Windows only for the one-command install. The addon itself is the same everywhere.

---

## Technical Notes

Rootlight is a standard in-game addon. When the game reports that you have finished gathering, opening or fishing something, Rootlight reads the node name and your map position, normalises variants to their main node type and stores the point in an account-wide saved-variables database, one table per category. If a known pin already sits within the merge radius, the existing entry is refreshed instead of a new one being written.

Drawing is done with ordinary world map and minimap pins. Each pin knows its category, so the per-category mode, per-node filters, alpha values and icon scale apply without rebuilding the database. The tracking circle and edge pins are computed from your current position only when the minimap updates. Nothing is injected into the game client and nothing is read from its memory — everything goes through the normal addon interface.

---

## Credits

Based on [GatherMate2](https://github.com/Nevcairiel/GatherMate2) by kagaro, xinhuan and nevcairiel.

---

<sub>Third-party tool, not affiliated with World of Warcraft: Forever developers. Using it may violate the game's Terms of Service. Use at your own risk.</sub>
