# Interaction & UX Design

Deliberate UX decisions, product boundaries, and game-aligned interaction rules behind DSP Workshop's editor.

## 1. Viewport Camera & Navigation

- Mouse wheel zoom uses exponential log-damping (`zoomSmoothAtCursor` / `stepSmoothZoom`) anchored to the ground point under the cursor, with a horizon safety guard so oblique angles never throw the camera to infinity. Pan, orbit, fit-view, and reset-zoom cancel any residual zoom momentum immediately.
- Users can toggle between Perspective and Orthographic views; clicking the compass aligns north, `Home` always frames the full factory regardless of selection, and `Q`/`E` adjusts pitch.
- Arrow keys (`↑`, `↓`, `←`, `→`) exclusively nudge the active ghost preview in Build, Belt, Sorter, and Paste modes (no-op in Select mode). Camera panning is strictly `WASD` and right-mouse drag.
- When the canvas is empty and no placement drag or belt/sorter step is active, camera panning (`WASD` and right-drag) is locked and scroll zoom anchors to `(0, 0)` so users do not lose the origin before placing the first building.
- Floating translucent HUD panels sit over a full-bleed 3D viewport (`#3b424b` slate canvas). Native HTML `title=` attributes and `<select>` elements are replaced by Base UI portal tooltips, popovers, and custom controls.
- Unsupported build menu slots stay visible in a disabled state to keep 1:1 *Dyson Sphere Program* category and hotkey slot positions. Height/tilt reset hotkeys (`0` / `Ctrl+0`) are intentionally omitted so `0` cleanly serves Category 3 slot 10 (Spray Coater) without conflict; standard aliases `Ctrl+Shift+Z` (Redo) and `Shift+Tab` (reverse category cycle) are kept alongside `Ctrl+Y` and `Tab`. The editor targets desktop browsers with WebGL 2 hardware acceleration.

## 2. Picking & Occlusion (Opaque vs. X-Ray)

The core picking rule is simple: what you can see is what you can pick or snap to.

- In normal (opaque) mode, solid building bodies occlude belts, sorters, ports, and slots behind them. Clicking or snapping hits the frontmost visible surface, preventing accidental clicks through walls.
- In X-Ray mode (`V`), building hulls render as a single uniform translucent layer so tall vertical stacks (like 15-tier Matrix Labs) stay readable instead of piling up to opaque. Picking and port/slot snapping skip solid bodies and target interior belts, sorters, and ports directly. Dragging the X-Ray opacity slider to `100%` disables X-Ray mode (`xrayFacilities = false`) while keeping the last chosen ratio (`10%–95%`, default `30%`) for when X-Ray is toggled back on.
- Selection and manipulation rules:
  - `Tab` cycles overlapping targets under the ray (`pickOverlappingAtRay`) in single-pick mode, or cycles active category filters in multi-selection mode (`Shift+Tab` reverses).
  - `Shift + Hover/Click` performs Windows-Explorer-style inclusive range selection along a belt chain or vertical stack, keeping the selection anchor.
  - `Alt + Hover/Click` selects the entire connected belt chain or full vertical stack; `Alt + Box Drag` expands any enclosed belt or stacked building to its full chain or stack.
  - Multi-selection category chips support click to filter, `Ctrl+Click` to select multiple categories, and `Right Click` to exclude a category.
  - Pressing `R` in Select mode reverses every distinct belt chain touched by the selection and all selected sorters in one undo step (`input <-> output`).
  - Pressing `X` / `Delete` enforces stack-safe dismantling: lower layers cannot be deleted unless every layer stacked above them is also selected (blocked buildings stay selected with a warning toast).

## 3. Core Editing Tools

### Facility Placement (`1`–`9` categories)
- Supports native DSP stacking (Labs up to 15, Depots/Tanks/Splitters/Automatic Pilers up to 8, Logistics Distributor atop Depot with matching yaw) and `Tab` cycling of Splitter layouts `A`/`B`/`C`.
- Drag-array placement defaults to 2D rectangles (up to `15×15`); hold `Shift` for single-axis lines up to `40`, including 10-cell grid-stride dragging for Tesla Towers and Wind Turbines. Native spacing cycles via `Tab` or `-`/`=` (`[-1, 0, 1/3, 1/2, 1, 2, 3, 4]` for standard facilities and `[-2..5]` for grid-stride power facilities).
- Regular facilities always align to integer grid cells (`Ctrl` disables entity snapping only). The 5 resource extractors (Mining Machine, Advanced Mining Machine, Geothermal Power Station, Water Pump, Oil Extractor) default to free fractional positioning (`Alt` snaps to integer grid) and support `±1°` fine rotation via `-`/`=` while `R` stays `90°`.
- Belt-mounted addons (Traffic Monitor, Spray Coater, Automatic Piler) snap onto compatible belts and support elevation (`PgUp`/`PgDn` or `Shift + Wheel`) and `0.01`-grid precision locking (`Middle Click`).
- Minimum spacing rings for PLS, ILS, and Advanced Miners appear only while actively holding or previewing a relevant building.

### Conveyor Belt Routing
- Supports both click-start → click-end and press-drag-release placement (pausing at end selection if diagnostics block immediate landing). `R` cycles `X→Y`, `Y→X`, and `Direct` diagonal paths (or exit yaw while vertical); `Shift` locks a single axis; `Tab` toggles vertical elevator mode.
- `G` cycles crossing behavior (`Auto Over`, `Auto Under`, `Flat`), and `-`/`=` tilts belt bank angle `±15°` (or adjusts pure-vertical exit yaw `±15°`). `PgUp`/`PgDn` or `Shift + Wheel` snaps fractional heights to the next integer layer in the requested direction (`floor + count` up, `ceil - count` down). `Alt` forces anchor and `Ctrl` disables auto-seam.

### Sorter Connection
- Supports both click-to-click and press-drag-release linking between facility slots and conveyor belts, including 3D ray-to-Bezier projection onto elevated belts.
- Respects native span (`1..4` grid cells), skew angle, and belt-centerline tolerance. `-`/`=` rolls sorter orientation `±90°`; `Ctrl` disables snapping and `Alt` forces anchor.

### Copy & Batch Paste (`Ctrl+C` / `Ctrl+V`)
- Copying immediately enters continuous stamp mode with a live 3D ghost preview; pressing `Ctrl+C` again during paste preview copies the active module directly as a native `BLUEPRINT:` string.
- Pressing `Ctrl+V` on the canvas (outside text inputs) with a native `BLUEPRINT:` clipboard string enters interactive 3D paste preview even on an empty canvas. If decoding fails, the Blueprint Manager opens pre-filled with the raw text for inspection.
- Dragging stamps a 2D rectangular tiled array by default (capped at `15×15` tiles and `2000` preview buildings; hold `Shift` for single-axis lock up to `25` tiles) with adjustable spacing (`Tab` / `-`/`=`) and unified seam stitching (belt-to-belt seams, T-merges, port/slot bindings, and vertical stack snapping).
- `Ctrl` disables automatic belt seam merging; pure-transport modules support layer elevation (`PgUp`/`PgDn` or `Shift + Wheel`) and `0.01` precision lock (`Middle Click`).
- Pressing `Ctrl+A` selects all buildings without triggering `A` camera panning.

## 4. Inspector & Visual Range Overlays

- Single selection exposes building-specific parameters aligned with native DSP: recipes with exact fractional/integer per-second rates, proliferator mode, depot/battle-base partition sliders and per-slot filters, splitter priority and filter, traffic monitor flow targets/alarms/256-color palette, PLS/ILS storage slots/port bindings/drone and vessel sliders, turret target priorities and groups, and Holo Beacon text/tags/visibility/color.
- Spatial geometry fields (position, yaw, belt tilt, splitter layout, sorter endpoints/span) are read-only in the Inspector. All spatial edits happen on the 3D canvas so snapping, collision, and topology rules stay unified.
- Selecting any belt segment displays the chain's start and end connected facilities in the Inspector with click-to-focus navigation.
- Multi-selection shows grouped building-type chips at the top. Port- and orientation-specific controls (Splitter priorities, PLS/ILS port bindings) are single-selection-only. Clicking a single category chip opens batch parameter editors for that family and shows its range rings or power links. Selecting 2+ category chips (`Ctrl+Click`) hides parameter editors while keeping 3D highlighting, range overlays, and shared actions (`X`, `R`, `Ctrl+C`).
- `Sorter Disconnect Alerts` default to ON, while `No Power Coverage Alerts` default to OFF to avoid noisy unpowered warnings before power poles are placed. Selecting any power node displays both its transmission links and its supply coverage circle.
- All item, recipe, and signal-icon pickers cap visible height to 3 rows with bilingual smart search (Chinese Pinyin/initials, English acronym/word-prefix, and numeric ID). Item and recipe hover cards omit flavor text, wattage, and HP, and format durations and throughput rates as exact mixed fractions (such as `1 1/2/s`).

## 5. Blueprint Manager & Multi-Tab Workflow

- Title, description, author, custom version, creation time, external attributes, and cover icon layout commit on blur or `Enter` and rewrite only the header plus `MD5F` without decompressing the payload.
- External blueprints containing foundation data (`BPReformData`), non-standard latitude segments, unsupported facilities, or multi-area layouts show clear warnings or banners. Metadata editing and re-export remain lossless even when canvas import is disabled.
- Dropping a `.txt` blueprint file onto the window always opens the Blueprint Manager pre-filled with the file contents (whether the canvas is empty or not), so users can review metadata and choose between importing or pasting as a module.
- Exporting "Selected Only (N)" in the Blueprint Manager always exports the full unfiltered selection matching `N`, even when Inspector category filter chips are active.
- "New" (in the hamburger menu, with an external-link indicator) always opens a fresh blank tab. Loading the Demo Line and "Open as New Blueprint" load in-place on an empty canvas and open a fresh tab when the current canvas is non-empty, avoiding overwrite prompts.
