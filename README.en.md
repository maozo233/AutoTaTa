<p align="center"><img src="assets/app-icon.png" width="132" height="132" alt="AutoTaTa" /></p>
<h1 align="center">AutoTaTa</h1>
<p align="center">An unofficial desktop automation companion for 塔塔冒险队 on Windows Android emulators.<br />Connects via ADB or the MuMu SDK for lineup deployment, fishing, treasure hunting, and rafting.</p>
<p align="center"><a href="README.md">简体中文</a> · <strong>English</strong> &nbsp;·&nbsp; <a href="#interactions">Interactions</a> &nbsp;·&nbsp; <a href="#design--engineering-trade-offs">Design & Engineering</a> &nbsp;·&nbsp; <a href="#quick-start--limitations">Quick Start & Limits</a> &nbsp;·&nbsp; <a href="docs/KNOWN_ISSUES.en.md">Known Issues</a></p>
<p align="center">
  <img src="https://img.shields.io/badge/Version-0.2.36-4285F4" alt="Version: 0.2.36" />
  <img src="https://img.shields.io/badge/Maintenance-Stopped-71717A" alt="Maintenance: Stopped" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-4CAF50" alt="License: PolyForm Noncommercial 1.0.0" /></a>
  <img src="https://img.shields.io/badge/Stack-Python%20%7C%20PySide6-18181B" alt="Stack: Python | PySide6" />
  <img src="https://img.shields.io/badge/Platform-Windows-526075" alt="Platform: Windows" />
</p>

<p align="center"><a href="docs/media/home.png"><picture><source media="(max-width: 600px)" srcset="docs/media/window-home.svg" /><img src="docs/media/cover-en.svg" width="75%" alt="Full AutoTaTa home window with entries for Lineup, Fishing, Treasure and Rafting" /></picture></a></p>

## Why AutoTaTa

Copying a formation means switching between a guide and the emulator, finding each character in the inventory, and checking its position. Fishing keeps players watching the float, while rafting asks them to pick from the same rewards round after round. With AutoTaTa, players supply a formation image, rank preferred rewards, and set spending limits up front—fewer trips back to the guide, fewer repetitive clicks, and more time for the adventure itself.

> [!IMPORTANT]
> **Prerequisites & Maintenance Status**: Runtime automation depends on a Windows Android emulator connected via [Android Platform Tools ADB](https://developer.android.com/tools/releases/platform-tools) or the [MuMu Emulator](https://mumu.163.com/) SDK. Maintenance ended on **October 28, 2026** and the project is frozen at `0.2.36` as a source and design-engineering record. No bundled installer is distributed, and compatibility with newer game or emulator versions is unverified. See [Maintenance record](docs/MAINTENANCE.md).

**Windows · 0.2.36 · Maintenance ended**　Select a window to view it at full resolution.

<table>
  <tr>
    <td width="50%" align="center" valign="top"><div><a href="docs/media/lineup.png"><img src="docs/media/preview-lineup.svg" width="75%" alt="Lineup" /></a></div><strong>Lineup</strong><br />Deploy a shared formation and correct individual tiles.</td>
    <td width="50%" align="center" valign="top"><div><a href="docs/media/fishing.png"><img src="docs/media/preview-fishing.svg" width="75%" alt="Fishing" /></a></div><strong>Fishing</strong><br />Automate casting and coordinate bait use with teammates.</td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top"><div><a href="docs/media/treasure.png"><img src="docs/media/preview-treasure.svg" width="75%" alt="Treasure" /></a></div><strong>Treasure</strong><br />Read the live board and compare the odds on unopened tiles.</td>
    <td width="50%" align="center" valign="top"><div><a href="docs/media/rafting.png"><img src="docs/media/preview-rafting.svg" width="75%" alt="Rafting" /></a></div><strong>Rafting</strong><br />Adjust the boat multiplier and drag rewards into priority order.</td>
  </tr>
</table>

## Interactions

Each of the four loops was captured from the live `0.2.36` window and follows a single action, with a static fallback shown automatically when `prefers-reduced-motion: reduce` is enabled. All four were recorded offline with sample formation and board data.

### Lineup · Deploy a team from a shared formation

Paste a guide screenshot or a shared formation. AutoTaTa identifies characters across evolution stages and reads their target positions—keeping units already in place, repositioning retained units, and filling gaps from inventory (substituting from the same evolution line when an exact stage is missing).

A question mark flags an uncertain match. Once the run stops, select the tile to pick a character or mark it empty. The loop shows clearing the tenth tile.

<p align="center"><a href="docs/media/interaction-lineup.png"><picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/window-lineup.svg" /><img src="docs/media/interaction-lineup.svg" width="383" alt="The rightmost question mark in row two opens the editor. Choosing Set empty clears that tile." /></picture></a></p>

Both 5×5 and 3×4 formations require the entire friendly board. Crop out opponents and buttons from a wide screenshot; if a row is already missing from a five-row board, capture it again even if that row was empty. [Lineup guide (Chinese)](docs/USAGE.md#一键上阵第一版)

### Treasure · Compare the odds before digging

Live recognition reads the emulator through the MuMu SDK. The solver uses treasure silhouettes to infer shapes and sizes, then combines them with revealed empty tiles and known treasure cells to compute the hit probability on each unopened tile. Odds refresh once a board change is confirmed, while the player chooses where to dig.

Players can also correct a tile or adjust the treasure configuration. In the demo, marking the recommended center tile as empty shifts the recommendation to four surrounding tiles.

<p align="center"><a href="docs/media/interaction-treasure.png"><picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/window-treasure.svg" /><img src="docs/media/interaction-treasure.svg" width="510" alt="The center tile changes from a 44% recommendation to empty. Four surrounding tiles now show 45%." /></picture></a></p>

### Rafting · Set the boat multiplier and rank rewards

Players can change the boat multiplier during a run, with the new setting taking effect before the next spin. Rewards are ordered from left to right—dragging the third card to the front makes it the first choice whenever it appears in a three-way offer. Once a boat budget is set, spins and reward collection run automatically; free spins do not spend the budget, and a boat purchase prompt stops the run.

<p align="center"><a href="docs/media/interaction-rewards.png"><picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/window-rafting.svg" /><img src="docs/media/interaction-rewards.svg" width="428" alt="The third reward card moves to the front and the previous first and second cards shift right." /></picture></a></p>

### Fishing · Set a rod budget and share baiting duties

The assistant casts and plays fish automatically. With automatic baiting enabled, it checks rod grade and current luck; when luck is low, it waits for teammates to restore it first and only scatters local bait within budget if the wait times out.

Rod and bait use are tracked separately. The demo changes the rod budget from `0` (unlimited) to `30`, updating the live counter below to `0 / 30`.

<p align="center"><a href="docs/media/interaction-fishing.png"><picture><source media="(prefers-reduced-motion: reduce)" srcset="docs/media/window-fishing.svg" /><img src="docs/media/interaction-fishing.svg" width="424" alt="In the full fishing window, changing the rod budget from 0 (unlimited) to 30 updates the counter to 0 / 30." /></picture></a></p>

## Design & Engineering Trade-offs

- **Treat uncertainty and failure states as first-class UI instead of blind clicks.** Lineup separates empty, confirmed, and uncertain cells so question marks can be corrected in place; Treasure allows direct tile overrides with instant recalculation. Missing rows, unrecognized screens, or purchase prompts halt automation rather than risking unintended spending. [Cell editor](docs/media/lineup-editor.png) · [Treasure screen](docs/media/treasure.png)
- **Organize around player tasks and keep spending limits visible on the active page.** The home screen exposes four focused entry points, and each task page keeps device status, parameters, and an explicit stop button together—placing the rod budget beside its live counter and expressing reward priority as a single draggable row. [Home screen](docs/media/home.png) · [Fishing screen](docs/media/fishing.png)
- **Pair exact enumeration with a labeled sampling fallback.** The treasure solver enumerates every valid board layout matching current marks first; when the search space exceeds the interactive latency budget, it falls back to sampling and explicitly labels results as estimates so the desktop UI stays responsive.

## Architecture & Implementation

Product scope, information hierarchy, the Figma visual and component system, interaction rules, and end-to-end Windows verification were led by the designer—reworking AI drafts in Figma and checking fidelity against the running app. **AI-Assisted Engineering** accelerated Qt Quick and Python implementation, failure-sample replay, and regression testing, while the designer owned trust boundaries and stop conditions. [Design process (Chinese)](docs/DESIGN_AND_AI.md)

```mermaid
flowchart LR
    Emu["Windows Android Emulator<br/>ADB / MuMu SDK"] --> CV["Local Capture & CV<br/>Image Match + OCR"]
    CV --> Core["Task Engines & Solver<br/>Lineup · Fishing · Rafting · Treasure"]
    Core --> UI["Qt Quick / PySide6 UI<br/>Live Status & In-Place Correction"]
    UI -. "Manual Override / Budget / Stop" .-> Core
```

The desktop UI is built with **Qt Quick and PySide6**, while runtime automation relies entirely on local computer vision, OCR, and combinatorial solving rather than online LLMs. Key entry points: [UI components](assets/ui) · [Lineup implementation](lineup) · [Treasure solver](treasure/solver.py) · [Validation notes (Chinese)](docs/VALIDATION_SUMMARY.md)

## Quick Start & Limitations

This repository distributes source code and design materials without a bundled executable; game asset packs, recognition templates, field captures, and some runtime dependencies are excluded. After setting up the Python environment described in [Environment and reproduction guide (Chinese)](docs/SOURCE_DISTRIBUTION.md), you can inspect the asset inventory or run the standalone treasure solver tests from the repository root:

```powershell
python tools/check_source_assets.py
python -m unittest tests.test_treasure_solver tests.test_treasure_enumeration
```

Across 25 deduplicated source images collected from 40 records on two machines, replay reduced uncertain lineup cells **from 12 to 8** while preserving previously confirmed identities. Version `0.2.36` passed **197 lineup regression checks**, though end-to-end in-game deployment was still awaiting a final retest when maintenance ended.

- **Lineup** can still miss or misidentify characters; typing keywords in the manual editor occasionally fails to narrow the candidate list.
- **Treasure** can misread the board; presets cover stages 1–24, while higher stages lack continuous in-game verification.
- **Some dropdowns** can let clicks pass through to controls underneath. [All known issues](docs/KNOWN_ISSUES.en.md)

<details>
<summary>Troubleshooting</summary>

- **Why are there no `.exe` installers or recognition templates in the repository?** To respect third-party copyright and asset boundaries, game artwork, recognition templates, field captures, and proprietary runtime dependencies are omitted. The repository focuses on source code, QML components, and standalone solver tests.
- **Why does Lineup reject my cropped formation screenshot?** Both 5×5 and 3×4 formations must include the full friendly board. Opponents and bottom buttons may be cropped out, but if an entire row is missing from a five-row board—even an empty row—the screenshot must be retaken.
- **Does `0.2.36` still work with current game or emulator releases?** The last functional update was on **October 24, 2026**, and the project was frozen on **October 28, 2026**. Compatibility is limited to the game and emulator versions from that period, with Issues closed and no further updates planned.

</details>

## License & Boundaries

Human and AI-assisted contributions that the author can license are covered by **PolyForm Noncommercial 1.0.0** (source-available, noncommercial; not an OSI open-source license). Commercial use requires separate permission, and any use or redistribution must retain the license text and `Required Notice: Copyright 2026 maozo (https://github.com/maozo233)`. This is an unofficial personal project frozen at `0.2.36` with no bundled installers, compatibility guarantees, or support; third-party software, fonts, trademarks, and game artwork visible in screenshots retain their respective rights.

[License](LICENSE) · [Notice](NOTICE.md) · [Scope](docs/legal/LICENSE_SCOPE.md) · [Third-party notices](docs/legal/THIRD_PARTY_NOTICES.md) · [Disclaimer](docs/legal/DISCLAIMER.md)

<!-- If the portfolio and contact links return, give them their own level-two heading here. -->
