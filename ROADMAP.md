# vEditor — New Map Roadmap

> **Goal:** Build an entirely new FiveM map with Unreal-style tools inside vEditor (Landscape, Roads, Modular Buildings / PCG), without using any Los Santos map content.
>
> **Status:** In progress — the first tools (New World) are being built and tried on a test server; they are not in a
> release yet · Last updated 2026-12-09

---

## Current status

- [x] vEditor is fully Rust native, with no Python and no webview
- [x] GTA V file reading/writing is done in native Rust
- [ ] **New World** (in progress, not released yet): a world of its own beside the World — landscapes (sculpt, or import a
  heightmap as in Unreal Engine's Landscape mode), four painted material layers, grass, props, and Export to FiveM as a
  resource. Tried in game: an exported landscape shows; far pieces do not load yet (the LOD hierarchy comes next).

**Existing features to build on:** MLO Tools ground brushes (Sculpt, Smooth, Flatten, Ramp, Paint), Rebuild Navmesh, traffic path editing (`.ynd`), Map Colours, Timecycle Editor, Remove from Game

---

## Showcase

New World as vEditor draws it today: a work in progress, not a picture from the game. The test land (2 km × 2 km) was
shaped and painted by a script with the same sculpt, erosion and paint code as New World's brushes; the 1,500 trees
are GTA V's own props placed on it.

| | |
|---|---|
| ![A mountain valley seen from above in New World](showcase/new-world-overview.jpg) | ![Pine trees and grass on the valley floor, at eye height](showcase/new-world-valley.jpg) |
| Sculpted mountains with eroded slopes, painted by slope and height | On the valley floor: the game's trees and the grass New World grows |
| ![Paint mode with four material layers: grass, dirt, rock and snow](showcase/new-world-paint.jpg) | ![The Export to FiveM dialog over the world](showcase/new-world-export.jpg) |
| Paint: four material layers, each with its share of the land | Export to FiveM: the world becomes a resource folder (data only, no script) |

---

## Design principles

1. **Author in pieces, export merged:** The editor works with modules, splines and heightfields. On export, merge them into one drawable per building or per cell to keep entity and draw-call counts low.
2. **Deterministic generation:** Everything random comes from a seed. The project file stores only seeds and the user's edits (overrides).
3. **Regenerate only what changed:** Use dirty flags and spread work across cores with `rayon` so edits show up immediately while dragging.
4. **Every phase is testable in game:** Each phase ends with something that loads on a local server.
5. **Original content only:** No assets imported from other games, no real brands, no models copied from the real world.

---

## Overview

| Phase | Name | Main outcome | Rough time* |
|---|---|---|---|
| 0 | World Project & Export Pipeline | Project format, cell partitioning, one-click export to a resource | 2–4 weeks |
| 1 | Test Island & Landscape | Test island in the ocean with terrain and collision | 1–2 months |
| 2 | Roads | Spline road system, junctions, working AI traffic | 2–3 months |
| 3 | Modular Buildings & PCG | Buildings from module kits + grammar; whole blocks from a seed | 3–6 months |
| 4 | LOD / Occlusion / Streaming | Automatic LODs, occluders, ymap partitioning | 2–4 months |
| 5 | Lighting & Materials | Vertex light baking, LOD lights, material baking | 1–2 months (can overlap other phases) |
| 6 | Game Systems | Navmesh, scenarios, popzones, audio, water, maps | 2–3 months |
| 7 | Full Map | A complete new map a server can run on | Depends on city size |

\* Rough solo estimates. Total is **about 1–1.5 years or more**, not counting art (textures, trim sheets, props).

---

## Phase 0 — World Project & Export Pipeline

**Goal:** A project structure for the map, and a single step to get work from the editor into the game.

- [x] World project format: metadata in JSON, heightfields and paint as binary chunks (`.vworld`); seeds and overrides come with the generators
- [x] Project format versioning from the first version
- [ ] Split the world into cells (world partition) for export and streaming — landscapes are already exported in tiles
- [x] Export pipeline → FiveM resource (`fxmanifest.lua`, `stream/`)
- [ ] One-click Build & Restart resource on a local server
- [ ] Determinism test: the same seed must produce the same output hash

**Done when:** One box building and flat ground export as a resource, load on a local server, and collision works.

---

## Phase 1 — Test Island & Landscape

**Goal:** A test island in the ocean, far from Los Santos, to test the pipeline without clashing with the base game's systems.

- [x] Heightfield data (f32, split into tiles)
- [x] Brushes: Sculpt, Smooth, Flatten, Ramp, Noise, Erosion (thermal and hydraulic), Mirror
- [x] Paint 4 layers → store weights as vertex colors, as the `terrain_cb_*` shader family expects
- [ ] Terrain material presets — materials with their own pictures, normal maps, collision surface and grass exist; presets not yet
- [x] Grass grown where a material is painted, exported as the game's own grass batches
- [x] Props: the game's props or your own models, placed on the ground
- [x] Export each tile: `.ydr` mesh + LOD mesh + `.ybn` collision (collision at full resolution, not simplified yet)
- [ ] Island shoreline and water

**Done when:** You can walk and drive on a 1×1 km island with no holes or seams between tiles, and FPS is stable.

**Risks:** Seams between tiles (edge vertices must be shared); 4-layer limit per mesh.

---

## Phase 2 — Roads

**Goal:** A spline road system that curves and branches, exporting mesh, collision and AI vehicle paths.

### Data and editing
- [ ] Road graph: `Node` (endpoint/junction), `Edge` (control points + tangents), `Profile` (road cross-section)
- [ ] Profile presets: 2-lane, 4-lane with median, alley, highway (lane / sidewalk / curb / median strips)
- [ ] Editing: place points, drag handles, extend from an end, click mid-road to branch (splits the edge and creates a junction node automatically)
- [ ] The system reads how many roads meet and at what angles, picks T, X or Y automatically, and allows per-junction overrides

### Geometry
- [ ] Sample by true length (arc-length) so textures don't stretch
- [ ] Rotation-minimizing frames + road banking
- [ ] Subdivide segments by curvature
- [ ] Enforce a minimum curve radius larger than half the road width, so the inner edge doesn't fold over itself

### Export
- [ ] Road mesh with UVs, split into pieces per cell
- [ ] Lane markings: baked into the texture along the UVs, or as a separate decal mesh
- [ ] Collision with correct materials (asphalt / pavement / curb)
- [ ] Auto-generate `.ynd` from lane counts, including junction data and heightmaps for new junctions
- [ ] Flatten the ground under roads and blend the slope into the landscape

### Junctions and roadside
- [ ] Junctions v1: prefab pieces with sockets (T, X, roundabout)
- [ ] Props along splines: street lights + LOD lights, traffic lights at junctions, signs, trees
- [ ] Junctions v2: computed from the angles of incoming roads (offset → intersect → fillet corners → triangulate)
- [ ] Highway ramps and bridges

**Done when:** The island has a road network, and AI vehicles drive through junctions correctly.

---

## Phase 3 — Modular Buildings & PCG

**Goal:** Generate buildings from module kits with rules (shape grammar), whole blocks from a seed, with per-bay edits by the user.

### Module kit
- [ ] Grid standard document: bay widths (1/2/4 m), floor height (3–3.5 m), pivot and axis rules
- [ ] Module schema: type, size in grid units, allowed floors (ground/middle/top), connection points
- [ ] Parametric module generators in Rust: wall, window (frame + glass + sill), balcony, door/shopfront, corner, cornice, parapet, roof
- [ ] Trim sheet + atlas per style, and tint palettes

### Grammar and randomness
- [ ] Grammar engine with Unreal PCG–style syntax (weights, `*`, `+`, `[ ]` grouping)
- [ ] Hierarchy: footprint → building mass → floors (ground/middle/top/roof) → bays → modules
- [ ] Pattern-level randomness: random per building and per column, not per bay
- [ ] UI to lock or swap individual bays (stored as overrides)

### Export
- [ ] Merge into one drawable per building (or per facade for large buildings) with 2–3 materials
- [ ] Glass as its own material
- [ ] Emissive mask for windows lit at night
- [ ] Box collision following the building mass
- [ ] Archetypes in `.ytyp` + entities in `.ymap` with correct bounding boxes and lodDist

### City layout
- [ ] Subdivide blocks from the road graph → lots → footprints
- [ ] Scatter props, trees and grass (Poisson disk + grass instance batches)

### First style
- [ ] 3–5 storey shophouses / apartments

**Done when:** A block of 20+ buildings generates from a seed in a few seconds, exports, and can be walked around in game.

---

## Phase 4 — LOD, Occlusion, Streaming

**Goal:** The city doesn't pop in or vanish at a distance, and FPS in dense areas is acceptable.

- [ ] Automatic LOD hierarchy: HD → LOD → SLOD1–3 (next: landscapes first)
- [ ] Mesh simplification (e.g. `meshopt`) and merged LODs per block
- [ ] Bake facade images into textures for box-shaped building LODs
- [ ] lodDist rules and parent/child linking
- [ ] Auto-generate box occluders from building masses
- [ ] Split ymaps per cell with correct streaming extents
- [ ] Budget checker: entities per ymap, texture memory, oversized-asset warnings
- [ ] Debug views: color by LOD level, streaming extent bounds

**Done when:** From 1 km away the whole city is visible with no holes, and downtown FPS meets the target you set.

---

## Phase 5 — Lighting & Materials

- [ ] Bake ambient lighting (AO / natural & artificial ambient) into vertex colors
- [ ] Auto-generate light entities + LOD lights from street lights and windows
- [ ] Layered material graph → baked into textures for the game's standard shaders
- [ ] Timecycle modifier zones (building on the Timecycle Editor)

**Done when:** New buildings and roads look consistent with the base game by day and by night.

---

## Phase 6 — Game Systems

- [ ] Rebuild navmesh for new areas, with sidewalks marked for peds
- [ ] Auto-generate scenario points from props (benches, smoking spots, etc.)
- [ ] Popzones and zone names
- [ ] Audio zones (`.rel`)
- [ ] Water (`water.xml`) for coastlines and rivers
- [ ] Radar and pause map generated from the new world (building on Map Colours)
- [ ] Connect MLO Tools to generated buildings so some can be entered

**Done when:** Peds walk on sidewalks, AI traffic runs, ambient audio and water are correct, and the in-game maps show the new city.

---

## Phase 7 — Full Map

**Goal:** Grow the test island into a complete new map a server can run on.

- [ ] Choose where the map lives:
  - (a) Hide all of Los Santos and put the new city in its place
  - (b) Place the new city in open ocean and keep players in it
- [ ] If (a): hide all Los Santos ymaps/entities (extend Remove from Game to the whole map) and replace every base system: paths, navmesh, popzones, water, radar/pause map, interiors, audio zones and timecycle regions — first part built (empty map, collision and road-node files under the game's names, plus water), not yet tried in game
- [ ] More districts and styles: downtown, residential, industrial, rural
- [ ] Hand-placed landmark (hero) buildings
- [ ] Move coordinates in the server's scripts to the new map: spawn points, shops, garages, job locations, etc.
- [ ] Performance pass across the whole map
- [ ] Test with many real players at once

**Done when:** Players can use every server system on the new map without ever going to Los Santos.

---

## Ongoing work across all phases

- [ ] Undo/redo for every generator
- [ ] Set regeneration time targets (e.g. one road segment, one building) and measure them
- [ ] Project format migrations between versions
- [ ] Documentation on authoring modules and style files for other people

---

## Risks and open questions

- **Legacy or Enhanced:** A target has to be chosen, since texture formats and renderers differ.
- **Engine limits at city scale:** Real numbers for entity counts and streaming memory are unknown; measure from Phase 1.
  Measured so far: the game's grass batches hold at most 1,023 plants; its hills draw HD up to ~170 m (median), LOD
  400 m, SLOD1 1 km, SLOD2 2.5 km and SLOD3 up to 15 km; a texture written with a reference count of 0 is the likely
  cause of a crash we saw (fixed; not yet proven in game).
- **Game systems tied to Los Santos:** If the base map is fully hidden, some game systems may depend on the old coordinates; test before deciding in Phase 7.
- **Art cost:** PCG reduces it, but many textures, trim sheets and props are still needed.
- **Computed junctions:** The hardest part of the road system; start with prefab junctions.

---

## Platform agreement notes

- All work falls under the Rockstar Creator Platform License Agreement and the Mod Guidelines.
- No maps or assets imported from other games, whether Rockstar's or other developers'.
- No real brands, real vehicle models, or buildings copied from the real world.
- If the city is inspired by a real place, get clear confirmation from Cfx.re before launch.