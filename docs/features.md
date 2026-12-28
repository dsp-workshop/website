# DSP Workshop — Features & User Guide

English | [简体中文](./features.zh-CN.md)

**DSP Workshop** ([dspws.net](https://dspws.net)) is a browser-based 3D factory and blueprint designer for *Dyson Sphere Program*, aligned with game version **`0.10.35.29659`**. Blueprint editing, placement diagnostics, and native codec work all run locally in your browser with no account or server upload.

---

## Core Capabilities

### 1. Native Blueprint Import, Export & Metadata
- Paste, upload, or drag-and-drop standard `BLUEPRINT:0` / `BLUEPRINT:1` strings and `.txt` files onto the canvas. Dropping a `.txt` file always opens the Blueprint Manager pre-filled with its contents, whether the canvas is empty or not, so you can review metadata before choosing how to load it.
- Supports single-area, multi-area cross-tropic, full-equatorial, and polar-cap blueprints on a 3D spherical planetary grid. Export either the entire canvas or `Selected Only (N)` (always exporting the full current selection) back into the game.
- Edit the blueprint title (inline on the top bar or inside the Blueprint Manager), description, cover icon layout (`None (NoIcon)` and `1-1` through `5-2`), cover icons, author, custom version, creation timestamp, and external fields without decompressing the payload. Foundation data (`BPReformData`) and unsupported facilities stay untouched.
- Press `Ctrl+V` with an external `BLUEPRINT:` string on the canvas (even when empty) to jump straight into live 3D paste preview. You can also load from the Blueprint Manager via `Paste as Module` or `Open as New Blueprint`.
- Press `Ctrl+C` while in paste preview to copy the active preview module directly as a native `BLUEPRINT:` string.
- From the top-left menu, load the built-in 222-building demo production line (`Load Demo Line`) or open a blank tab (`New`). Loading a demo line or opening a blueprint as new when the current canvas is non-empty opens a separate browser tab automatically so existing work is never overwritten.
- Workspaces live purely in the active tab's memory and are not auto-saved to browser storage or the cloud. Closing or reloading an edited tab prompts for confirmation; export a `.txt` file or copy the `BLUEPRINT:` string to keep your design.

### 2. Full-Planet 3D Building (`48` Building Types / `60` Facilities)
- Covers all planetary facilities across logistics, production, power, extraction, Dyson launching, defense, and Holo Beacons.
- Follows native stacking rules: Matrix Labs up to `15` layers, Storage Depots (including Depot Mk.I atop Splitters and Depot Mk.II atop Battlefield Analysis Bases), Storage Tanks, Splitters, and Automatic Pilers up to `8` layers, Spray Coaters up to `32` layers, and Logistics Distributors atop top-layer Depots (up to layer `9`). Upper stacked layers can be rotated freely where native blueprint pasting permits.
- Drag-array placement builds 2D rectangles by default (up to `25×25`) and locks to a single axis with `Shift` (up to `80`), including 10-cell grid-stride layouts for Tesla Towers and Wind Turbines. Cycle integer spacing (`0`–`4`) with `Tab` or step continuously with `-`/`=` using the current keyboard step; switch Splitter A/B/C layouts with `Tab`.
- Conveyor belts support `X→Y`, `Y→X`, and `Direct` routing with either click-to-click or press-drag-release placement. You can lock a single axis (`Shift`), change elevation (`PgUp`/`PgDn` or `Shift + Wheel`), build vertical elevator towers (`Tab`), cycle automatic over/under crossing (`G`), and bank-tilt belts in `±15°` steps (`-`/`=`).
- Sorters snap between facility slots and ground or elevated belts using click-to-click or press-drag-release placement, with `±45°` roll (`-`/`=`) and live span, skew, and centerline checks.
- Copy and paste support continuous stamping, 2D rectangular (`20×20`, up to `6,000` preview buildings) or single-axis (`Shift`, up to `50` tiles) drag-tiling with adjustable stride (`Tab` across `[-3, +3]` or `-`/`=` by step), automatic belt seams, T-merges, port/slot stitching, and `<`/`>` config copy-paste across facilities. Multi-zone cross-tropic blueprints rotate in `180°` steps and snap directly to tropic anchors.
- Deleting lower layers of a vertical stack without selecting the layers above them is blocked with a warning so upper buildings never float.
- Edit history keeps up to `200` incremental undo/redo steps (`Ctrl+Z` / `Ctrl+Y` / `Ctrl+H`).

### 3. 4-Decimal Precision & Relative Offset Input
- Press `[` or `]` in any placement, belt, sorter, or paste tool to cycle keyboard step precision across five tiers: `1`, `0.1`, `0.01`, `0.001`, and `0.0001` grid cells. Pointer movement still snaps naturally to the grid or entity anchors; step size applies only to keyboard adjustments.
- Outside pinned micro-adjust mode, keyboard step starts at `1` and resets to `1` whenever you finish placing or exit the tool.
- Middle-click to pin or unpin the active preview in place. Pinned mode switches to your session-saved micro-adjust step (default `0.01`) so you can nudge exact coordinates without pointer drift.
- Press `Enter` to open the relative offset bar (`ΔX` / `ΔY` / `ΔZ`, plus gap spacing when batching). It accepts up to 4 decimal places, fractions (such as `1/3`), and `+`/`-` expressions. Confirming applies the offset and stays in micro-adjust mode so you can chain further offsets; `Esc` cancels and restores the prior pose.
- While holding the mouse button to drag-place belts or sorters, arrow keys and elevation keys are temporarily disabled to prevent accidental nudges.

### 4. Live Collision, Rule & Alert Diagnostics
- Runs real-time placement and collision checks across the spherical planet: 3D collider overlap, belt deduplication overlap, ground/stack/depot support, elevation and polar bounds, port/slot conflicts, sorter geometry, EM-Rail Ejector firing clearance, per-planet caps, and minimum spacing rules (PLS/ILS, Advanced Miners, Ejectors, Power Nodes, Wind Turbines, Geothermal Stations, Plasma Turrets, Shields, and Battlefield Analysis Bases).
- The docked Diagnostics panel groups issues into three tabs: **Rules** (placement and collision conflicts), **Unlinked** (disconnected sorters), and **No Power** (unpowered buildings). Click any entry to select and focus the building in 3D.
- The **Rules** tab includes an `Ignore diagnostics when building` switch so you can place through collision or spacing warnings when needed (hard `±250` polar bounds and connection capacity limits still apply).
- Disconnected-sorter 3D icons default to on and unpowered-building icons default to off; both can be toggled inside their Diagnostics tabs or in Display Settings.

### 5. Facility Inspector, Visual Overlays & Large-Blueprint Performance
- Inspect and batch-edit facility settings: recipes (with exact fractional or integer per-second rates), proliferator modes, lab synthesis/research modes, depot and battle-base partitions and filters, splitter priorities, traffic monitor flow targets/alarms/256-color palettes, PLS/ILS storage slots/port bindings/drone and vessel sliders, turret priorities and groups, and Holo Beacon text, tags, visibility, and colors.
- Spatial geometry fields (coordinates, yaw, tilt, splitter layout, sorter endpoints) are read-only in the Inspector; adjust spatial layout directly on the 3D canvas.
- When multiple buildings are selected, click (or press `Tab`) on category chips at the top of the Inspector to filter by type, `Ctrl + Click` to combine categories, or `Right Click` to exclude one. Batch edits, reversals (`R`), dismantling (`X`), and range overlays follow the active filter.
- X-Ray mode (`V`) provides independent `0%–100%` opacity sliders for belts, sorters, and other facilities (`0%` hides a category completely and skips it during picking and marquee selection), compositing each translucent category as a single uniform layer so tall stacks stay readable while different translucent categories remain visible through one another.
- Display Settings (top-left menu) lets you toggle slot/port guides, flow animations, recipe and belt signal icons, roof facing indicators, wireframe edges, alert badges, and interface language (English / 中文). Item, recipe, and signal pickers support searching by name, Chinese Pinyin/initials, English acronyms, and numeric IDs.
- Large whole-planet factories (up to 200k+ buildings) stay responsive through streamed chunk rendering, automatic Near/Mid/Far LOD switching, and background Web Workers for blueprint codec, diagnostics, and paste checks.
- Narrow screens and touch devices automatically open in a read-only 3D viewer supporting 1-finger orbit, 2-finger pan/zoom, tap-to-inspect building details, loading the demo line, and importing or exporting blueprints unchanged.

---

## Keyboard & Mouse Shortcuts

### Camera & Display
| Input | Action |
| --- | --- |
| `W` `A` `S` `D` / `Right Drag` | Pan across the planet surface (with flick inertia on drag) |
| `Middle Drag` | Orbit camera |
| `Scroll Wheel` | Cursor-anchored smooth zoom |
| `Q` / `E` | Pitch camera |
| `Top-Right Compass` | Click compass to snap North; toggle Perspective / Orthographic projection |
| `Home` | Frame full factory |
| `V` | Toggle X-Ray view |
| `C` | Toggle interior slot/port guides & occluded transport |
| `?` | Open full shortcuts reference |

### Selection & Editing
| Input | Action |
| --- | --- |
| `Left Click / Drag` | Pick / Box select |
| `Ctrl + Click / Drag` | Add / Toggle selection |
| `Alt + Box Drag` | Box-select including full connected belt chains & vertical stacks |
| `Ctrl + A` | Select all buildings |
| `Shift + Hover / Click` | Range-select belt segment or stacked layers (between anchor and target) |
| `Alt + Hover / Click` | Select entire connected belt chain or full vertical stack (`Ctrl + Alt + Click` toggles the whole chain/stack) |
| `Tab` / `Shift + Tab` | Cycle overlapping targets / Cycle active category in multi-selection (`Shift + Tab` reverses) |
| `Middle Click` | Eyedropper (switch to hovered building tool) |
| `R` | Reverse selected conveyor belt chain(s) or selected sorter(s) |
| `<` / `>` | Copy / Apply building config |
| `Ctrl + C` / `Ctrl + V` | Copy / Paste module or external `BLUEPRINT:` string (`Ctrl + C` again in paste preview copies native `BLUEPRINT:` string) |
| `X` / `Delete` | Dismantle selected (or category-filtered) buildings (stack-safe) |
| `Ctrl + Z` / `Ctrl + Y` / `Ctrl + Shift + Z` | Undo / Redo |
| `Ctrl + H` | Toggle Edit History |
| `Right Click` / `Esc` | Close open Diagnostics/History panel first, then clear selection or exit |

### Building, Belt, Sorter & Paste Tools
| Input | Action |
| --- | --- |
| `1`–`9` | Open build category (double-tap to switch) / pick item (`1`–`9` / `0`) |
| `R` | Rotate 90° (Build/Paste; `180°` for belt-snapped addons or multi-zone Paste) · Cycle route mode / vertical yaw (Belt) |
| `Tab` | Splitter A/B/C layout · Vertical belt mode · Batch (`0`–`4`) / tile (`-3`–`+3`) spacing |
| `G` | Cycle belt auto-crossing (`Auto Over` / `Auto Under` / `Flat`) |
| `-` / `=` | Belt tilt `±15°` (or vertical exit yaw `±15°`) · Sorter roll `±45°` · Extractor fine rotate `±1°` · Step-based drag/tile spacing |
| `↑` `↓` `←` `→` | Nudge preview by current keyboard step |
| `PgUp` / `PgDn` / `Shift + Wheel` | Adjust layer elevation (Belt, Sorter, Traffic Monitor, Spray Coater, transport-only Paste) |
| `[` / `]` | Cycle keyboard step (`1`, `0.1`, `0.01`, `0.001`, `0.0001`; resets to `1` when unpinned, persists when pinned) |
| `Middle Click` | Pin / unpin preview (uses session-saved micro-adjust step, default `0.01`) |
| `Enter` | Open relative direct-offset bar (`ΔX` / `ΔY` / `ΔZ` / gap; supports 4 decimals, fractions, and `+/-`) |
| `Shift` | Single-axis lock (Build / Paste / Belt / Sorter) |
| `Alt` | Force anchor (Belt / Sorter) |
| `Ctrl` | Disable entity snapping (Build / Sorter) · Disable auto-seam (Belt / Paste) |
| `Right Click` / `Esc` | Step back / Exit active tool |

---

## System Requirements & Feedback

- Modern desktop Chrome, Edge, or Firefox with WebGL 2 hardware acceleration enabled is recommended for full editing; phones and narrow tablets work as a read-only 3D touch viewer.
- Report bugs or suggest features at [github.com/dsp-workshop/website/issues](https://github.com/dsp-workshop/website/issues).
