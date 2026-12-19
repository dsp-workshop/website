# DSP Workshop — Features & User Guide

English | [简体中文](./features.zh-CN.md)

**DSP Workshop** ([dspws.net](https://dspws.net)) is a browser-based 3D factory and blueprint designer for *Dyson Sphere Program* (aligned with game version **`0.10.35.29659`**). All blueprint editing, diagnostics, and native codec operations run directly in your browser.

---

## Core Capabilities

### 1. Native Blueprint Import, Export & Metadata Manager
- **Lossless Native Codec & Drag-and-Drop**: Directly paste, upload, or drag-and-drop standard `BLUEPRINT:0` / `BLUEPRINT:1` strings and `.txt` files onto the canvas — dropping a `.txt` file always opens the Blueprint Manager pre-filled with its contents (whether the canvas is empty or non-empty). Export the full canvas or `Selected Only (N)` (which always exports the full current selection) back into the game.
- **Zero-Decompression Metadata Editing**: Edit blueprint title, description, cover icon layout (`None (NoIcon)`, `1-1` through `5-2`), cover icons, author, version, creation timestamp, and external attributes without decompressing the payload — preserving foundations (`BPReformData`) and unsupported facilities verbatim.
- **Module Merging & Direct `Ctrl+V` Paste**: Paste any external `BLUEPRINT:` string directly onto the canvas with `Ctrl+V` (even on an empty canvas) to enter live 3D ghost preview immediately, use `Paste as Module` in the Blueprint Manager, or open it in a fresh browser tab (`Open as New Blueprint`).
- **Quick Native Blueprint Copy**: Press `Ctrl+C` while in Paste Preview to copy the active preview selection directly as a native DSP `BLUEPRINT:` string.
- **Facility Summary**: Inspect exact building counts, game version, and byte size inside the Blueprint Manager.

### 2. Full 3D Interactive Factory Design (`48` Building Types / `60` Facilities)
- **Complete Planetary Facility Set**: Logistics, Production, Power, Extraction, Dyson Launching, Combat/Defense, and Holo Beacons.
- **Facility Placement**: Native stacking (Matrix Labs, Storage Depots, Storage Tanks, Splitters, Automatic Pilers, Logistics Distributors), 2D rectangular or single-axis (`Shift`) drag-array building (including 10-cell grid-stride power poles & wind turbines) with native spacing (`Tab` / `-` `=`, including `1/3` and `1/2` grid gaps), and Splitter A/B/C layout cycling.
- **Smart Conveyor Belt Routing**: `X→Y`, `Y→X`, and `Direct` routing modes, click-to-click or hold-drag-release placement, single-axis locking, multi-layer elevation, vertical elevator towers, automatic over/under belt crossing, and `±15°` bank tilt.
- **Sorter Linking**: Click-to-click or hold-drag-release snapping between facility slots and ground or elevated belts with native span/skew validation.
- **Copy, Tiled Paste & Config Transfer**: Continuous stamping, 2D rectangular or single-axis (`Shift`) drag-tiling with adjustable spacing, automatic belt seam / T-merge / port & slot binding stitching, and `<` / `>` configuration copy-paste across facilities.
- **Stack-Safe Dismantling**: Deleting lower layers of a vertical stack (Labs, Depots, Tanks, Splitters, Automatic Pilers, Distributors) without selecting the upper layers above them is blocked with a warning toast so upper buildings are never left floating.
- **Undo / Redo & History Panel**: Up to `200` incremental edit steps (`Ctrl+Z` / `Ctrl+Y` / `Ctrl+H`).

### 3. Native Collision, Rule & Latitude Diagnostics
- **Real-Time Game Rules**: Checks 3D collider overlap, belt deduplication overlap, ground/stack/depot support, elevation bounds, port/slot conflicts, sorter geometry, facility minimum spacing (PLS/ILS, Advanced Miner, EM-Rail Ejector, Power Nodes, Wind, Geothermal, Plasma, Shield, Battlefield Analysis Base), EM-Rail Ejector firing clearance, and per-planet caps.
- **Planetary Latitude Zone & Capacity Diagnostics**: Select the target planetary latitude zone (equatorial `28.8°` through polar zones) in the bottom-right Diagnostics panel and switch between dynamic per-row latitude checks and worst-case narrowest-band checks to verify both longitude/latitude capacity and high-latitude collision safety.
- **Visual Alerts & Click-to-Frame**: `Sorter Disconnect Alerts` are enabled by default (with `No Power Coverage Alerts` toggleable in display settings). Click any diagnostic entry to select and focus the exact offending building in 3D.

### 4. Detailed Facility Inspector & Visual Overlays
- Configure recipes (with exact fractional/integer per-second rate readouts), proliferator modes, lab synthesis/research modes, depot & battle-base slot partitions/filters, splitter input/output priorities, traffic monitor per-period flow targets/alarms/256-color palettes, PLS/ILS slots/port bindings/drone & vessel parameters, turret target priorities/groups, and Holo Beacon text/tags/visibility/colors. Geometry fields (position, rotation, tilt, splitter layout, sorter endpoints) are read-only in the Inspector — perform spatial edits directly on the 3D canvas.
- **Category Filtering & Batch Editing**: Multi-select buildings and click (or press `Tab`) on category chips to filter the active selection, `Ctrl+Click` to multi-select multiple categories, or `Right Click` to exclude a category — batch-editing settings, reversing belts/sorters (`R`), dismantling (`X`), and visualizing range overlays on the filtered subset.
- **X-Ray Mode (`V`)**: Single-layer translucent rendering of building hulls with adjustable opacity to inspect and directly select/snap to interior belts, sorters, and ports.
- **Bilingual UI & Smart Search**: Switch cleanly between 中文 and English; search items, recipes, and icons by name, Chinese Pinyin/initials, English acronym, or numeric ID.

---

## Keyboard & Mouse Shortcuts

### Camera & Display
| Input | Action |
| --- | --- |
| `W` `A` `S` `D` / `Right Drag` | Pan camera (locked on an empty canvas to keep the origin in view) |
| `Middle Drag` | Orbit camera |
| `Scroll Wheel` | Cursor-anchored smooth zoom (origin-anchored on an empty canvas) |
| `Q` / `E` | Pitch camera |
| `Home` | Frame full factory |
| `V` | Toggle X-Ray view |
| `C` (hold) | Peek interior slot/port guides & occluded transport |
| `?` | Open full shortcuts reference |

### Selection & Editing
| Input | Action |
| --- | --- |
| `Left Click / Drag` | Pick / Box select |
| `Ctrl + Click / Drag` | Add / Toggle selection |
| `Alt + Box Drag` | Box-select including full connected belt chains & vertical stacks |
| `Ctrl + A` | Select all buildings |
| `Shift + Hover / Click` | Range-select belt segment or stacked layers (between anchor and target) |
| `Alt + Hover / Click` | Select entire connected belt chain or full vertical stack |
| `Tab` / `Shift + Tab` | Cycle overlapping targets / Cycle active category in multi-selection (`Shift + Tab` reverses) |
| `Middle Click` | Eyedropper (pick hovered building tool) |
| `R` | Reverse selected conveyor belt chain(s) or selected sorter(s) |
| `<` / `>` | Copy / Apply building config |
| `Ctrl + C` / `Ctrl + V` | Copy / Paste module or external `BLUEPRINT:` string (`Ctrl + C` again in paste preview copies native `BLUEPRINT:` string) |
| `X` / `Delete` | Dismantle selected (or category-filtered) buildings (stack-safe) |
| `Ctrl + Z` / `Ctrl + Y` / `Ctrl + Shift + Z` | Undo / Redo |
| `Ctrl + H` | Toggle Edit History |
| `Right Click` / `Esc` | Cancel / Exit |

### Building, Belt, Sorter & Paste Tools
| Input | Action |
| --- | --- |
| `1`–`9` | Open build category (double-tap to switch) / pick item (`1`–`9` / `0`) |
| `R` | Rotate 90° (Build/Paste) · Cycle route mode / vertical yaw (Belt) |
| `Tab` | Splitter A/B/C layout · Vertical belt mode · Batch / tile spacing (`Tab` / `-` `=`) |
| `G` | Cycle belt auto-crossing (`Auto Over` / `Auto Under` / `Flat`) |
| `-` / `=` | Belt tilt `±15°` (or vertical exit yaw `±15°`) · Sorter roll `±90°` · Extractor fine rotate `±1°` · Drag/tile spacing |
| `↑` `↓` `←` `→` | Nudge preview |
| `PgUp` / `PgDn` / `Shift + Wheel` | Adjust layer elevation (Belt, Sorter, Addons, pure-transport Paste) |
| `Middle Click` | Toggle `0.01`-grid precision lock (Belt, Sorter, Addons, pure-transport Paste) |
| `Shift` | Single-axis lock (Build / Paste / Belt / Sorter) |
| `Alt` | Snap to grid (Resource Extractors) · Force anchor (Belt / Sorter) |
| `Ctrl` | Disable entity snapping (Build / Sorter) · Disable auto-seam (Belt / Paste) |
| `Right Click` / `Esc` | Step back / Exit active tool |

---

## System Requirements & Feedback

- **Recommended Browser**: Modern desktop Chrome, Edge, or Firefox with WebGL 2 hardware acceleration enabled.
- **Feedback & Bug Reports**: Open an issue at [github.com/dsp-workshop/website/issues](https://github.com/dsp-workshop/website/issues).
