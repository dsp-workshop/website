# Interaction & UX Design

This document captures the deliberate UX decisions and game-aligned interaction rules behind DSP Workshop's editor ([dspws.net](https://dspws.net)).

## 1. Viewport Camera & Navigation

- **Cursor-Anchored Smooth Zoom**: Mouse wheel zoom uses exponential log-damping anchored to the ground point under the cursor, with a horizon safety guard so oblique angles never throw the camera to infinity. Pan, orbit, fit-view, and reset-zoom immediately cancel any residual zoom momentum.
- **Empty-Canvas Pan Lock**: When the canvas is empty and no active placement drag or belt/sorter step is underway, camera panning (`WASD` and right-drag) is locked and scroll zoom anchors to the world origin `(0, 0)` so users never lose the origin before placing the first building.
- **Dual Projection & Framing**: Instant toggle between Perspective and Orthographic views; compass click aligns north; `Home` always frames the full factory regardless of active selection; `Q`/`E` adjusts pitch.
- **Strict Separation of Camera Pan vs. Ghost Nudge**: Arrow keys (`↑`, `↓`, `←`, `→`) exclusively nudge the active ghost preview in Build, Belt, Sorter, and Paste modes (no-op in Select mode). Camera panning is strictly `WASD` and right-mouse drag.
- **HUD Minimalism, Shortcuts & Platform Target**: Floating translucent HUD panels sit over a full-bleed 3D viewport (`#3b424b` slate canvas) with consistent custom tooltips, popovers, and controls. Unsupported build menu slots remain visible in a disabled state to preserve exact 1:1 *Dyson Sphere Program* category and hotkey slot positions. Height/tilt reset hotkeys (`0` / `Ctrl+0`) are intentionally omitted so `0` cleanly serves Category 3 slot 10 (Spray Coater) without conflict, while standard aliases `Ctrl+Shift+Z` (Redo) and `Shift+Tab` (reverse category cycle) are retained alongside `Ctrl+Y` and `Tab`. The application targets desktop browsers with WebGL 2 hardware acceleration.

## 2. Picking & Occlusion Philosophy (Opaque vs. X-Ray)

A core principle of the designer is **"what you can see is what you can pick or snap to"**:

- **Normal (Opaque) Mode**: Solid building bodies occlude belts, sorters, ports, and slots behind them. Clicking or snapping hits the frontmost visible surface — preventing accidental clicks through solid walls.
- **X-Ray Mode (`V`) & Opacity Slider Semantics**: Building hulls render as a single uniform translucent layer (so tall vertical stacks such as 15-tier Matrix Labs stay legible instead of accumulating to opaque). Picking and port/slot snapping skip solid building bodies and prioritize interior belts, sorters, and ports directly. Dragging the X-Ray opacity slider to `100%` disables X-Ray mode while preserving the last chosen translucent ratio (`10%–95%`, default `30%`) so toggling X-Ray back on restores the user's preferred opacity.
- **Chain, Stack & Multi-Category Selection**:
  - `Tab` cycles overlapping targets under the ray in single-pick mode, or cycles active category filters in multi-selection mode.
  - `Shift + Hover/Click` performs Windows-Explorer-style inclusive range selection along a belt chain or vertical building stack (preserving the anchor).
  - `Alt + Hover/Click` selects the entire connected belt chain or full vertical building stack; `Alt + Box Drag` expands any enclosed belt or stacked building to its full chain/stack.
  - Multi-selection category chips support click to filter, `Ctrl+Click` to multi-select categories, and `Right Click` to exclude a category; `R` (reverses every distinct belt chain touched by the selection and all selected sorters in one undo step) and `X` (dismantle, stack-safe so lower layers cannot be deleted without selecting upper layers above them) operate directly on the filtered selection.

## 3. Core Editing Tools

### Facility Placement (`1`–`9` categories)
- Supports native DSP stacking (Labs up to 15, Depots/Tanks/Splitters/Automatic Pilers up to 8, Logistics Distributor atop Depot with matching yaw), default 2D rectangular drag-array placement (up to `15×15`, or single-axis up to `40` while holding `Shift`, including 10-cell grid-stride dragging for Tesla Towers and Wind Turbines) with native DSP `Tab` / `-` `=` spacing (`[-1, 0, 1/3, 1/2, 1, 2, 3, 4]` for standard facilities and `[-2..5]` for grid-stride power facilities), and `Tab` cycling of Splitter layouts `A`/`B`/`C`.
- Regular facilities always align to integer grid cells (`Ctrl` disables entity snapping only). The 5 resource extractors (Mining Machine, Advanced Mining Machine, Geothermal Power Station, Water Pump, Oil Extractor) default to free fractional positioning (`Alt` snaps to integer grid) and support `±1°` fine rotation via `-`/`=` while `R` remains `90°`.
- Belt-mounted addons (Traffic Monitor, Spray Coater, Automatic Piler) snap onto compatible belts and support elevation (`PgUp`/`PgDn` or `Shift + Wheel`) and `0.01`-grid precision locking (`Middle Click`).
- **Logistics Station Spacing Preview**: Minimum spacing rings for PLS/ILS/Advanced Miner appear only while actively holding/previewing a relevant building.

### Conveyor Belt Routing
- Supports both click-start → click-end and press-drag-release placement (pausing at end selection if diagnostics block immediate landing).
- `R` cycles `X→Y`, `Y→X`, and `Direct` diagonal paths (or exit yaw while vertical); `Shift` locks a single axis; `Tab` toggles vertical elevator mode.
- `G` cycles crossing behavior (`Auto Over`, `Auto Under`, `Flat`); `-`/`=` tilts belt bank angle `±15°` (or adjusts pure-vertical exit yaw `±15°`); `PgUp`/`PgDn` or `Shift + Wheel` snaps fractional heights to the next integer layer in the requested direction (`floor + count` up, `ceil - count` down); `Alt` forces anchor; `Ctrl` disables auto-seam.

### Sorter Connection
- Supports both click-to-click and press-drag-release linking between facility slots and conveyor belts (including 3D ray-to-Bezier projection onto elevated belts).
- Respects native span (`1..4` grid cells), skew angle, and belt-centerline tolerance; `-`/`=` rolls sorter orientation `±90°`; `Ctrl` disables snapping; `Alt` forces anchor.

### Copy & Batch Paste (`Ctrl+C` / `Ctrl+V`)
- Copying immediately enters continuous stamp mode with a live 3D ghost preview; pressing `Ctrl+C` again during paste preview copies the module directly as a native `BLUEPRINT:` string.
- **Direct `Ctrl+V` External Blueprint Paste**: Pressing `Ctrl+V` on the canvas (outside text inputs) with a native `BLUEPRINT:` clipboard string immediately enters interactive 3D paste preview — even on an empty canvas — allowing direct placement without an intermediate dialog. If decoding fails, the Blueprint Manager opens pre-filled with the raw text for inspection.
- Dragging stamps a 2D rectangular tiled array by default (capped at `15×15` tiles and `2000` preview buildings; hold `Shift` for single-axis lock up to `25` tiles) with adjustable spacing (`Tab` / `-` `=`) and unified seam stitching (belt-to-belt seams, T-merges, port/slot bindings, and vertical stack snapping).
- `Ctrl` disables automatic seam merging; pure-transport modules support layer elevation (`PgUp`/`PgDn` or `Shift + Wheel`) and `0.01` precision lock (`Middle Click`).
- Pressing `Ctrl+A` selects all buildings cleanly without triggering `A` camera panning.

## 4. Inspector & Visual Range Overlays

- **Single Selection & Read-Only Geometry**: Exposes building-specific parameters aligned with native DSP (recipes with exact fractional/integer per-second rates, proliferator mode, depot/battle-base partition sliders and per-slot filters, splitter priority & filter, traffic monitor per-period target flow/alarms/256-color palette, PLS/ILS storage slots/port bindings/drone & vessel sliders, turret target priorities & groups, Holo Beacon text/tags/visibility/color). Spatial geometry fields (position, yaw, belt tilt, splitter layout, sorter endpoints/span) are read-only so all spatial edits stay canvas-driven.
- **Belt Chain Endpoint Navigation**: Selecting any belt segment displays the chain's start/end connected facilities in the inspector with click-to-focus navigation.
- **Multi-Selection Parameter Scope**: Displays grouped building-type chips at the top for live canvas filtering, batch editing, and category-scoped range rings / power links. Port- and orientation-specific controls (Splitter input/output priorities, PLS/ILS port bindings) are single-selection-only; selecting 2+ category filter chips (via `Ctrl+Click`) intentionally hides parameter editors while retaining 3D highlighting, range overlays, and shared actions (`X` dismantle, `R` reverse, `Ctrl+C` copy).
- **Default Alert Visibility**: `Sorter Disconnect Alerts` default to **ON** while `No Power Coverage Alerts` default to **OFF**, avoiding noisy unpowered warnings while drafting factory modules before power poles are laid down.
- **Power Facilities**: Selecting any power node displays both its transmission links and its merged factory power supply coverage.
- **Pickers & Hover Cards**: All item, recipe, and signal-icon pickers cap visible height to 3 rows with bilingual smart search (Chinese Pinyin/initials, English acronym/word-prefix, and numeric ID). Item/recipe hover cards omit flavor text, wattage, and HP, and format recipe durations and throughput rates as exact mixed fractions (e.g., `1 1/2/s`) rather than rounded decimals.

## 5. Blueprint Manager & Multi-Tab Workflow

- **Zero-Decompression Metadata Editing**: Title, description, author, custom version, creation time, external attributes, and cover icon layout commit on blur / `Enter` and rewrite only the header + `MD5F`.
- **Safe Lossless Round-Trip**: External blueprints containing foundation data (`BPReformData`), non-standard latitude segments, unsupported facilities, or multi-area layouts display clear warnings/banners; metadata editing and re-export always remain lossless even when canvas import is disabled.
- **Uniform Drag-and-Drop**: Dropping a `.txt` blueprint file onto the window always opens the Blueprint Manager pre-filled with the file contents (whether the canvas is empty or non-empty), so users can review metadata and choose between importing or pasting as a module.
- **"Selected Only (N)" Full-Selection Export**: Exporting "Selected Only (N)" inside the Blueprint Manager always exports the full unfiltered selection matching the displayed count `N`, even when Inspector category filter chips are active.
- **Multi-Tab Workflow**: `"New"` (inside the hamburger main menu, with an external-link indicator) always opens a fresh blank tab, while loading the Demo Line and `"Open as New Blueprint"` load in-place on an empty canvas and open cleanly in a fresh tab when the current canvas is non-empty, avoiding destructive overwrite prompts.
