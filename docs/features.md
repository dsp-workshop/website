# DSP Workshop — Features & User Guide

English | [简体中文](./features.zh-CN.md)

**DSP Workshop** ([dspws.net](https://dspws.net)) is a browser-based 3D factory and blueprint designer for *Dyson Sphere Program* (aligned with game version **`0.10.35.29659`**). All blueprint editing, diagnostics, and native codec operations run directly in your browser.

---

## Core Capabilities

### 1. Native Blueprint Import, Export & Metadata Manager
- Paste, upload, or drag-and-drop standard `BLUEPRINT:0` / `BLUEPRINT:1` strings and `.txt` files onto the canvas. Dropping a `.txt` file always opens the Blueprint Manager pre-filled with its contents, whether the canvas is empty or not. Export the full canvas or `Selected Only (N)` (always the full current selection) back into the game.
- Edit blueprint title (inline on the top bar or inside the Blueprint Manager), description, cover icon layout (`None (NoIcon)`, `1-1` through `5-2`), cover icons, author, version, creation timestamp, and external attributes without decompressing the payload. Foundations (`BPReformData`) and unsupported facilities stay intact.
- Paste any external `BLUEPRINT:` string directly onto the canvas with `Ctrl+V` (even on an empty canvas) to enter live 3D ghost preview immediately. You can also use `Paste as Module` in the Blueprint Manager or open it in a fresh tab via `Open as New Blueprint`.
- Press `Ctrl+C` while in Paste Preview to copy the active preview selection directly as a native DSP `BLUEPRINT:` string.
- Load the built-in 222-building Electromagnetic Matrix demo line (`Load Demo Line`) or open a blank workspace (`New`) from the top-left menu. Loading a new blueprint or demo line on a non-empty canvas opens a fresh browser tab automatically so your current design is never overwritten.
- **Local in-memory session**: Canvases run purely in your active tab's memory and are **not** auto-saved to browser storage or the cloud (closing or reloading an edited tab prompts for confirmation). Export a `.txt` file or copy the `BLUEPRINT:` string before closing the tab to save your work.

### 2. Full 3D Interactive Factory Design (`48` Building Types / `60` Facilities)
- Covers all planetary facilities: logistics, production, power, extraction, Dyson launching, combat/defense, and Holo Beacons.
- Placement follows native stacking rules: Matrix Labs up to `15` layers, Storage Depots, Storage Tanks, and Splitters up to `8` layers, Automatic Pilers uncapped up to planetary build height, and Logistics Distributors atop top-layer Depots. Drag-array building supports 2D rectangular fills by default and single-axis lines with `Shift`, including 10-cell grid-stride power poles and wind turbines. Adjust spacing with `Tab` or `-`/`=` (including `1/3` and `1/2` grid gaps), and cycle Splitter A/B/C layouts with `Tab`.
- Conveyor belt routing supports `X→Y`, `Y→X`, and `Direct` modes with click-to-click or hold-drag-release placement. It handles single-axis locking, multi-layer elevation, vertical elevator towers, automatic over/under belt crossing, and `±15°` bank tilt.
- Sorter linking supports click-to-click or hold-drag-release snapping between facility slots and ground or elevated belts, with native span and skew validation.
- Copy and paste support continuous stamping, 2D rectangular or single-axis (`Shift`) drag-tiling with adjustable spacing, automatic belt seam/T-merge and port/slot stitching, and `<`/`>` config copy-paste across facilities.
- Deleting lower layers of a vertical stack (Labs, Depots, Tanks, Splitters, Automatic Pilers, Distributors) without selecting the upper layers above them is blocked with a warning toast so upper buildings are never left floating.
- History stores up to `200` incremental undo/redo steps (`Ctrl+Z` / `Ctrl+Y` / `Ctrl+H`).

### 3. Native Collision, Rule & Latitude Diagnostics
- Validates 3D collider overlap, belt deduplication overlap, ground/stack/depot support, elevation bounds, port and slot conflicts, sorter geometry, EM-Rail Ejector firing clearance, and per-planet caps. Minimum spacing checks cover PLS/ILS, Advanced Miners, EM-Rail Ejectors, Power Nodes, Wind Turbines, Geothermal Stations, Plasma Turrets, Shields, and Battlefield Analysis Bases.
- Pick the target planetary latitude zone (equatorial `28.8°` through polar zones) in the bottom-right Diagnostics panel. Switch between dynamic per-row latitude checks and worst-case narrowest-band checks to verify both capacity and high-latitude collision safety.
- `Sorter Disconnect Alerts` are enabled by default; `No Power Coverage Alerts` can be toggled in Display Settings. Click any diagnostic entry to select and focus the offending building in 3D.

### 4. Detailed Facility Inspector & Visual Overlays
- Configure recipes (with exact fractional or integer per-second rates), proliferator modes, lab synthesis/research modes, depot and battle-base slot partitions/filters, and splitter input/output priorities. You can also edit traffic monitor flow targets, alarms, and 256-color palettes; PLS/ILS slots, port bindings, and drone/vessel parameters; turret target priorities and groups; and Holo Beacon text, tags, visibility, and colors.
- Geometry fields (position, rotation, tilt, splitter layout, sorter endpoints) are read-only in the Inspector; make spatial edits directly on the 3D canvas.
- With multiple buildings selected, click (or press `Tab`) on category chips to filter the active selection, `Ctrl+Click` to select multiple categories, or `Right Click` to exclude one. You can batch-edit settings, reverse belts/sorters (`R`), dismantle (`X`), and view range overlays on the filtered subset.
- X-Ray mode (`V`) renders building hulls as a single uniform translucent layer with adjustable opacity, so you can inspect and directly select or snap to interior belts, sorters, and ports.
- Display Settings (via the top-left menu) lets you independently toggle slot/port reference guides, belt/sorter flow animations, facility recipe and belt signal icons, roof facing indicators, building wireframe edges, and disconnect/power alert badges.
- Switch between 中文 and English, and search items, recipes, and icons by name, Chinese Pinyin/initials, English acronym, or numeric ID.

---

## Keyboard & Mouse Shortcuts

### Camera & Display
| Input | Action |
| --- | --- |
| `W` `A` `S` `D` / `Right Drag` | Pan camera (locked on an empty canvas to keep the origin in view) |
| `Middle Drag` | Orbit camera |
| `Scroll Wheel` | Cursor-anchored smooth zoom (origin-anchored on an empty canvas) |
| `Q` / `E` | Pitch camera |
| `Top-Right Compass` | Click compass to snap North; toggle Perspective / Orthographic camera projection |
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
