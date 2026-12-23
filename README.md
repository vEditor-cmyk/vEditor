# vEditor

**One window for GTA V / FiveM assets** — textures, models, props of your own, the map and its traffic paths,
interiors (MLOs) of your own, the colours of the radar and the pause map, timecycles, animations
and walk styles, clothing, tattoos, weapons and vehicles — reading the game's own files directly, with no
extracting first.

**[⬇ Download the latest version](https://github.com/vEditor-cmyk/vEditor/releases/latest)** — Windows, free ·
[what is new](CHANGELOG.md) · [what comes next](#roadmap) · [how to install](#download-and-install)

<a href="https://buymeacoffee.com/veditor"><img src="https://img.buymeacoffee.com/button-api/?text=Buy%20me%20a%20coffee&emoji=&slug=veditor&button_colour=FFDD00&font_colour=000000&font_family=Cookie&outline_colour=000000&coffee_colour=ffffff" alt="Buy me a coffee" height="40"></a>

vEditor is made for convenience: the everyday jobs of a FiveM server in one program instead of a handful.
I will keep adding tools as far as I can.

- **Native and fast.** Since version 3, vEditor is a native Windows program written in Rust: one program with
  nothing else to install. It spreads its work over your processor's cores at below-normal priority, so a game you
  have open keeps running. See [Performance](#performance).
- **Free.** Everything in vEditor is free to use. The one exception is AI from an online service: vEditor sells no
  AI of its own — it asks the service you choose, on your own subscription or API key, and that service bills you.
  Kimodo, the motion model that runs on your own computer, costs nothing. Every AI feature is optional. If vEditor
  saves you time and you would like to support it, you can [buy me a coffee](https://buymeacoffee.com/veditor) —
  never needed, always appreciated.
- **Private.** No account, no telemetry, nothing sent to a server of mine. By itself vEditor goes online for one thing
  only: when it starts it asks GitHub once whether a newer version is out (you can switch that off). Everything else
  happens when you ask for it: **Generate** on an AI feature, downloads you start yourself (Kimodo, the video
  reader), and talking to your own FiveM server (*Send to Game*, Attach Prop's *In Game*). Settings, API keys
  (encrypted by Windows for your account) and caches stay on your computer.

## The tools at a glance

Nothing is open when vEditor starts: the Start page lists the tools, and each opens in a tab of its own.

| Tool | Where | What it is for |
| --- | --- | --- |
| [Content Browser](#content-browser-and-the-games-files) | *View → Content Browser* (Ctrl+Space) | the game's files, your server's resources and any folder, `.rpf` archives opened like folders |
| [XML](#xml-as-codewalker-makes-it) | right-click a file | CodeWalker's XML of any file, and back again |
| [Textures](#textures) | a `.ytd`, `.ydr`, `.yft`; *Tools → Texture Batch* (Ctrl+4) | view, replace, optimize and shrink textures |
| [Image Editor](#image-editor) | *Tools → Image Editor* (Ctrl+8) | a picture editor laid out like Photoshop, with AI |
| [Models](#models) | open a model | the model with its textures, bones, collision and materials |
| [World and Map Editor](#world-and-map-editor) | *Tools → World* (Ctrl+1); View / Edit (Shift+1 / Shift+2) | the game's map with your server's maps on it; place, move and remove objects |
| [Traffic Paths](#traffic-paths) | World, Shift+3 | the roads traffic drives on, sidewalks, the navmesh |
| [MLO Tools](#mlo-tools) | World, Shift+4 | interiors of your own, built as in The Sims, with the ground and water around them |
| [Timecycle Editor](#timecycle-editor) | World, F6 | the game's light, sky and fog by weather and time of day |
| [Map Colours](#map-colours) | *Tools → Map Colours* | the radar and the pause map in colours of your own |
| [Animations](#animations) | *Tools → Animation Library* (Ctrl+2), *Attach Prop* (Ctrl+3) | play, edit, blend, import, capture; walk styles; props on bones; seats |
| [Cloth Tool](#cloth-tool) | *Tools → Cloth Tool* (Ctrl+5) | clothing packs, item numbers, duplicates, cloth physics, tattoos, pictures of clothes |
| [Hair Tool (BETA)](#hair-tool-beta) | *Tools → Hair Tool* | hairstyles made from nothing, as grooms |
| [Nature Tool (BETA)](#nature-tool-beta) | *Tools → Nature Tool* | trees, bushes, grass and rocks of your own, or in the place of the game's |
| [Weapon Tool](#weapon-tool) | *Tools → Weapon Tool* (Ctrl+6) | add-on weapons, skins, attachments |
| [Vehicle Tool](#vehicle-tool) | *Tools → Vehicle Tool* (Ctrl+7) | sirens, liveries, mods, plates, handling, new vehicles |
| [Prop Tool](#prop-tool) | *Tools → Prop Tool* | your OBJ / FBX / glTF models made into props |
| [3D Editor](#3d-editor) | *Tools → 3D Editor* | a model's mesh and its collision edited as in Blender |
| [AI](#ai-optional) | *File → AI Models…* | textures, tattoos, liveries and animations made by AI — all optional |

## Performance

vEditor 3 does the same jobs as the web app it replaces (2.0.3), with the same results, and most of them 8.3 to 205
times faster. Reading a server's vehicle resources is the exception: 1.2×.

| Job | What it works on | 2.0.3 (web app) | vEditor 3 | Faster |
| --- | --- | --: | --: | --: |
| Open the World | the game + a server's map: 6,164 map files, 161,109 archetypes | 10.5 s | 1.26 s | 8.3× |
| Vehicle Tool: read the server | 256 vehicle resources | 1.58 s | 1.33 s | 1.2× |
| Check All Vehicles, with textures | 24,382 textures · 1,859 findings | 165 s | 5.42 s | 30× |
| Texture Batch: list a folder | 2,129 files · 4,301 textures | 30.2 s | 0.147 s | 205× |
| Texture Batch: convert | 300 .ytd files → DXT, half size, mipmaps | 103 s | 4.06 s | 25× |

<details>
<summary>How this was measured</summary>

- **The same jobs, on the same files.** Each job was run by each program's own code. The time is the job itself, from
  start to result: the window around it is not counted, and neither is reading what a job needs first (the game's
  archives, the server's vehicles), which both programs keep once read. The web app's World had its map cache filled.
- **The same results, in every run.** Convert wrote the same 300 files (compared byte for byte), Check All
  Vehicles the same CSV, the two lists the same rows, the World the same number of map files and archetypes. The one
  difference is a message: for an escrow-encrypted file vEditor 3 says that it cannot be read, where 2.0.3 said "Bad magic".
- **Median of 5 runs** after a warm-up run, each run a fresh process, the two programs in turn,
  on a computer in everyday use (the processor 10–25 % busy before a run). The web app's times varied more between
  runs (Check All Vehicles 137–228 s) than vEditor 3's (5.21–5.76 s).
  The files were already in Windows' file cache.
- **Computer:** AMD Ryzen 7 7800X3D (8 cores, 16 threads), 48 GB RAM, Windows 11 Pro; the game, the
  server and the output on NVMe SSDs.
- **Files:** the game's own (game build 2612) and a FiveM server's resources: 256 vehicle resources, a folder of
  weapons for Texture Batch, its first 300 .ytd files for Convert.
- **Not compared here:** start-up time, memory use, and the first read of files that are not yet in Windows' file cache.

</details>

## Features

### The window

- **Tabs for tools and files** — open as many as you like; drag them into the order you want, right-click to close
  others or those to the left or right. A tool takes no memory until its tab is opened.
- **Details** down the right side — the settings and forms of the tool in front (*View → Details*).
- **Menu bar** — *File* (Open File…, Settings…, AI Models…, Folders…), *View*, *Tools*, *Game* (read the game and the
  resources again, Go to Coordinates…), *Help* (*Controls…* lists the keys of every view).
- **Asks before closing** a tab or the program with unsaved work.
- **Eight languages** — *File → Settings… → Language*: English, 简体中文, 日本語, 한국어, ไทย, Français, Español,
  Português. Menus, buttons, headings and fields are translated; longer descriptions and many tooltips are still in
  English for now. Files vEditor writes stay in English. A `lang\<code>.json` beside `vEditor.exe` (English text →
  your words) corrects or adds translations.

### Content Browser and the game's files

- **Reads the game directly** — every file of GTA V can be found by name (the Content Browser's search), opened or
  exported, with nothing to extract first. The game's own files are only read, never changed.
- **Content Browser** (Ctrl+Space) — the GTA V folder, your server's `resources` folders and any folder you add,
  side by side; `.rpf` archives open like folders. Grid or Details view, a colour per file type, search through
  everything below a folder (archives included), filters by type, sorting.
- **Work with files as in Explorer** — New Folder, Import, Rename (F2), Delete, Copy, Cut, Paste and Export (also
  **Export Raw**), many at once, on disk and inside archives; drag files and folders into another folder, in from
  Explorer or out to it; deleted files go to the Recycle Bin; right-click to make a new animation (`.ycd`) or texture
  dictionary (`.ytd`).
- **Tabs** of its own — each keeps its folder, search and selection, and they are there again next time.
- **Reload Map** — right-click a resource to see its map as it is now, without reading the whole world again.
- **RPF Explorer** (*Tools → RPF Explorer*) — open or create an `.rpf`, import and export files and folders, nested
  archives, rename, delete, defragment; textures inside an archive are edited and saved back in place.
- **Manifest (.ymf)** (*Tools → Manifest*) — the `_manifest.ymf` an MLO needs, made from the resource's own files.
- **Code editor** — `.lua`, `.meta`, `.xml`, `.json`, `server.cfg` and other text files in a tab, coloured as in VS
  Code: find and replace, go to line, comment out, copy and move lines, zoom. Large files stay quick (a 30 MB XML
  opens in well under a second). A backup is kept the first time you save.

### XML, as CodeWalker makes it

- **Export XML** — CodeWalker's XML of any file (textures as `.dds`, sounds as `.wav`), the XML Sollumz and
  CodeWalker read: `.ydr .ydd .yft .ytd .ycd .ybn .ymap .ytyp .ymt .ymf .ynd .ynv .ypt .awc .rel` and more.
- **Import XML** — `x.ydr.xml` → `x.ydr`, into a folder or straight into an archive; it asks before it writes over a
  file.
- **Edit Code (XML)** — a `.ymap`, `.ytyp`, `.ymt`, `.ynd` … opened as XML, edited and saved back into the file;
  mistakes are shown at their line and nothing is written.
- **No CodeWalker needed** — vEditor writes and reads this XML itself, byte for byte as CodeWalker does (checked on
  tens of thousands of the game's files).

### Textures

- **Texture dictionaries and embedded textures** (`.ytd`, `.ydr`, `.yft`) — size, format and mip levels of every
  texture, a preview, Import, Replace, Rename, Export (PNG or DDS), Delete. Pick many the way Explorer does and
  right-click for the menu. Imports PNG, JPG, WebP, BMP, TGA, GIF, TIFF and DDS.
- **Optimize** — DXT1 / DXT3 / DXT5 or BC7 (or let vEditor choose), mip levels, power-of-two sizes, downscaling —
  one texture or many at once, transparency kept right.
- **Really smaller files** — a model saved after its textures shrink gets smaller too, and so does the memory the
  server reports.
- **No flickering textures** — every compressed texture is kept to the sizes the game can load.
- **Texture Batch** (Ctrl+4) — every texture of every file in a folder in one list; filter, then convert or export
  all or a selection, over the originals (with a backup) or into a new folder.
- **AI…** and **Edit…** (in the [Image Editor](#image-editor)) on any texture.

### Image Editor

A picture editor laid out and driven like Photoshop, in a tab of its own (Ctrl+8).

- **Tools with Photoshop's keys** — Move, Marquee, Lasso, Magic Wand, Crop, Eyedropper, Brush, Pencil, Clone Stamp,
  Eraser, Gradient, Paint Bucket, Type, Shapes, Hand, Zoom; Free Transform (Ctrl+T); smart guides that snap to edges
  and layers.
- **Layers** — blend modes, opacity, locks, editable type layers, **Layer Style** (stroke, shadows, glows,
  overlays), merge, flatten; drag layers to reorder them.
- **Adjustments and filters** — Levels, Hue/Saturation, Color Balance, Exposure, blurs, sharpen, noise, emboss, high
  pass and more, previewed live.
- **AI on a part of the picture** — select an area, type what should be there (or nothing, to fill it in), and the
  answer comes back as a new layer.
- **Made for textures** — a tiled (3 × 3) view for textures that repeat, **Generate Normal Map** the way the game's
  normal maps are made, *Flip Green* for normal maps from Blender or Unity; *Save* puts the picture back into the
  texture.
- **Files** — its own `.vimg` keeps the layers; PNG, JPG, WebP, TGA, BMP, TIFF, GIF and DDS; Open Recent.

### Models

- **Model view** for `.ydr`, `.yft` and `.ydd` with their textures — moves as in Blender; Wireframe, Solid,
  Material Preview and Rendered shading.
- **Bones** — the skeleton as a tree; hide any part of the model by its bone.
- **Vehicles** — the textures found as the game finds them, the paint in any colour, every livery.
- **UV Page** — any texture laid out on its UV map next to the model wearing it: paint it in the Image Editor,
  import a picture or have AI make one, then replace the texture or add it as a new livery.
- **Collision** — `.ybn` files in 3D coloured by material; a model's own collision shown over it; **Edit
  Collision…** gives a model a collision of its own (a box, a box per piece, its own shape, or boxes you place),
  with the game's materials.
- **🎨 Materials…** — every shader value of the model with its name and help; drag a value and the view follows;
  saved into the model.
- **☀ Daylight…** — fixes interior pieces placed outside that look black by day.
- **`.ytyp` files** in a tab of their own — archetypes and their flags as named boxes.

### World and Map Editor

- **The game's map with your server on it** (Ctrl+1) — the real models and textures of the multiplayer map, plus
  the props, maps and MLOs of the resources your `server.cfg` starts. It is read when you open it; the other tools
  do not need it. Fly around, click any object to see what it is and which files it comes from.
- **Edit mode** (Shift+2) — place props one at a time or with a brush, move / rotate / scale with a gizmo, snapping,
  undo and redo, drag models in from the Content Browser. What you add to the game's map is saved as a `.ymap` of
  your own.
- **Edit your server's maps in place** — open a resource's map, move, turn or delete its objects, add props, save;
  **Back Up**, **Restore** and **Only This Map** (hides the rest of the world).
- **Map Files** — a map resource's ymaps, `.ytyp` files (archetypes, interiors, rooms, portals, entities),
  collision, models and textures, edited right in the Details panel.
- **Interiors** — an MLO is moved and turned as one piece; **Edit Interior** moves, adds and deletes the furniture
  and doors inside it.
- **Outliner** (objects by ymap), **flags as named boxes**, **Open where it comes from** for any object.
- **Make a Model of This Size…** — a scaled prop as a real model of that size, collision included.
- **Props and your game build** — props newer than your server's build are marked, with a warning before you use
  them; **Add to Folder…** copies props into a resource of yours under names of their own.
- **Prop pictures** — the Props list as thumbnails; **Prop Capture** (*Tools → Prop Capture*) takes pictures of many
  props at once (PNG, JPG or WebP, see-through or on a colour).
- **💡 Night lights** — windows, signs, street lamps and the city's far lights at the hours the game switches
  them on; click a light to find its object, or delete it.
- **Remove from Game…** — take a building or an interior of the game's map out, with its far models and lights,
  saved as a resource of its own.
- **Show ▾** — water, grass, sun shadows, the collision, occluders (what makes a player or an interior vanish from
  some camera angles), MLO bounds and more.

### Traffic Paths

*Paths* in the World (Shift+3) — the roads the game's traffic drives on, drawn over the world.

- **See** roads (two-way, one-way, no traffic, every lane with its direction), walkways, train tracks and
  population zones.
- **Draw roads** — click to lay nodes; join, split, reverse and delete roads; set lanes, speed, traffic density,
  traffic lights, stop signs and flags. Undo and redo.
- **🚶 Walkways** — paint where pedestrians walk and how many there are, or take sidewalks away.
- **🧱 Rebuild Navmesh** — the ground pedestrians walk on made anew for an area you changed (a plaza where
  buildings were taken away, a new floor). Seen in game: pedestrians walking there.
- **Save Paths** — as a resource of its own, ready to `ensure`, or back into the resource the paths came from.

### MLO Tools

*MLO* in the World (Shift+4) — an interior (MLO) of your own, drawn where it stands on the map and built as
a FiveM resource.

- **Start anywhere** — *MLO ▾ → New MLO…* and click the spot on the map; look in with the outside, ceilings and
  upper storeys hidden.
- **Build as in The Sims** — rooms (rectangles or any outline), walls on a grid — dragged cell by cell, at 45°,
  curved, full, half or knee high — each cell pushed in or out and painted; floors painted cell by cell; platforms,
  basements, a foundation; storeys with PgUp / PgDn. Dragging is real-time.
- **Stairs** — straight, L, U and spiral, with railings; a straight stair as a closed tunnel down to a basement.
- **Roofs, fences, columns and window shutters.**
- **🚇 Tunnels and 🪜 shafts** — tunnels drawn as a path, shafts up to a manhole with a ladder to climb, chambers
  where they meet.
- **Doors and windows** — 18 of the game's doors or doors made to fit, windows with or without glass; frame on,
  off, or none at all; a window's frame and glass in materials of their own. **Fit to the Building's Doorway**
  sizes a door to the doorway of the house around it — without stretching it.
- **A house of the game, opened up** — cut doors, windows and holes through a building of the map, delete faces,
  and drag its corners with **⬚ Points**; the game's files are never changed. The building is taken in by itself.
- **Props of the map** — click one to make it the MLO's and move it; *Build* takes it out of the map where it stood.
- **🩹 Decals** — stains, cracks, dirt and signs stamped or painted over any surface, as in Unreal Engine.
- **🔧 Pipes and 🏗 steel** — pipes, ducts, conduit and cable trays along walls and ceilings with bends and fixings;
  ceiling grids, I-beams, trusses and tubes.
- **The ground and water around it** — ground brushes as in Unreal Engine 5 (Sculpt, Smooth, Flatten, Ramp,
  Paint), the game's grass shown or taken away, **pools** with a ladder, **ponds**, **waterfalls** and **rivers**.
  Swimming seen in game.
- **Materials** — photo-real wood, tiles, stone, marble, brick, concrete, plaster and metal at real sizes, in four
  looks (Modern, Everyday, Run-down, Underground); duplicate and edit them, add your own, or have AI make one.
- **Easy editing** — gizmo (W / E / R), the handle on any corner dot, copy a room beside another or to the storey
  above, Alt+drag to copy, the grid turned to a room at an angle, undo and redo.
- **Build** (Ctrl+B) — a FiveM resource ready to `ensure`: the interior with its rooms, portals, models, textures,
  collision, its far (LOD) model and manifest. *Problems* lists what would go wrong in game, with a button to fix
  it. Seen in game: an interior built inside a house of the game, walked into through its doors.

### Timecycle Editor

- **Timecycle** in the World (F6): the world lit by the timecycle you edit — every **weather × time of day ×
  region** — drag a value or a point of the graph and the picture follows.
- **Your own set** — only what you change is kept; open an existing visual pack to look at it or carry on from it.
- **Export** as a ready-to-use resource: a *Script Resource* that changes the values while the game runs, or an *XML
  Resource* that also changes the sky colours.
- **Send to Game** — every change pushed into your running game as you make it, with the clock, the weather and a
  free camera following vEditor (F2 in game switches back to your own view).

### Map Colours

*Tools → Map Colours* — the map of the radar and the pause map in colours of your own, built as a FiveM resource.

- **Every colour of the map** — land, city blocks, main and minor roads, freeways, tunnels, railway, water depths,
  the open sea. Presets: the game's, vEditor's own, and every Tailwind CSS palette, dark or light.
- **Hillshade** — the land shaded from the game's own heights, flat like a printed atlas or smooth.
- **Zones** — areas you draw (the city, a beach, a desert) in colours of their own.
- **Roads, texts and postal codes of your own** — draw roads, write words in any font and language, import postal
  codes from a `postals.json`, CSV or Lua list.
- **Cayo Perico and Fort Zancudo** in the same colours; the military base built into the map itself.
- **Maps from resources** — build on a resource that adds roads to the map.
- **Build** a resource ready to `ensure`; **Export PNG** of the whole map, 1080p up to 8K.

### Animations

Four tools under *Tools*: **Animation Library** (Ctrl+2), **Animation Capture**, **Attach Prop** (Ctrl+3) and
**Interact Object**.

**Animation Library**

- **Every animation** — the game's (about 20,000 dictionaries), your server's resources, the `mods` folder and
  your own `.ycd` files, played on any of the game's characters; names exactly as `TaskPlayAnim` takes them.
  Search finds dictionaries and the animations inside them by name.
- **Upper body (flag 49)** — see an animation as `TaskPlayAnim` flag 49 plays it; *Auto* tells you which flag an
  animation needs.
- **Edit** — pose bones with the handle, keys on a timeline, many keys edited at once, mirror left ↔ right, thin
  out keys, smooth the back, copy and paste animations between dictionaries; save as `.ycd`.
- **Import** `.fbx`, `.bvh` and `.ycd` — motion from Blender, Unreal or Mixamo put on the game's skeleton —
  and **Replace** an animation with a file.
- **Motion from a Video** — a video of a person (a phone clip) turned into an animation, on your own computer. The
  first time, vEditor offers to set up its video reader (Google's MediaPipe, a download); reading a video needs
  [ffmpeg](https://ffmpeg.org).
- **AI Assistant** — describe a motion and get it as keyframes or as a whole motion (see [AI](#ai-optional)).
- **Characters** — up to 8 more characters in the scene, each with its own animation, standing free or attached to
  the first (a carry, a hug, a handshake); copy the Lua for both.
- **Scene Props** — a chair, sofa or table set down around the character to pose against.
- **Blend** — mix animations into a movement part by part (head, chest, arms, legs, down to a shoulder or a hand),
  as many as you like, each part mirrored on its own — talking on a radio while running, for example.
- **Walk Style** — a whole walk style (idle, walk, run, sprint, starts, stops, turns) made from the game's with your
  layer on top — a radio, a phone — with cover, two-handed weapons and every vehicle seat; exported as a resource
  ready to `ensure`. Seen in game.

**Animation Capture** — one animation or a whole queue (a dictionary, a resource, everything) as WebP frames, MP4,
WebM, animated WebP or GIF, any size, with a transparent background; looks and camera angles saved as presets.

**Attach Prop** — put props (the game's, your resources', your mods') on a character's bones, place them with the
handle, and copy the `AttachEntityToEntity` line — or your own config line with **Copy Custom** (written in a code
editor). **In Game** shows the props on your character in your running game as you move them, escrow-locked props
too.

**Interact Object** — a bench, a chair or a sofa and its seats for a sit script: place the character on each seat,
give each seat its animations, and copy the finished Lua config with an example script.

### Cloth Tool

*Tools → Cloth Tool* (Ctrl+5)

- **Your clothing packs as the game sees them** — in `server.cfg` order, with **the number every item has in
  game**; checks against the game's limits, VRAM estimates, FiveM's size warnings.
- **Edit Mode** — new packs, add models (your files or **any of the game's clothes**, seen in 3D before you add
  them) to the male, the female or both characters, delete, reorder, move between packs, copy or move items to the
  other character.
- **Paint Skin Weights** — paint which bones each vertex of an item follows, as in Blender's Weight Paint mode: the
  item on its character, standing or moving, brushes with falloff, X-Mirror, undo per stroke; saved with a backup
  first, only the weights that changed written.
- **Per item** — type, flags, audio, first-person model, physics, shop settings; **Change Type** (a prop into a hat,
  a component into a prop) moves the model to the right bone.
- **Duplicate check** — tells you when a model is already in a pack, listed by pack with each item's number in game.
- **Duplicates…** — a whole folder of clothes you got, checked against every pack your server starts (both
  characters, every type) and against itself: what is new, what is already on the server and where; *Copy the New
  Models To…* copies only the new ones, the folder itself unchanged.
- **Paint Cloth Physics… and Make Cloth** — paint which parts of an item move with the game's cloth and how far, and
  watch it swing on the character; on an item with no cloth, paint the parts that should move and *Make Cloth* makes
  the cloth (`.yld`) for them, the model backed up first.
- **Replacing the game's clothes** — the game's own items a pack streams over are listed with its own, numbered as
  in game (also when the pack brings its own `mp_m_freemode_01.ymt` with more numbers), and its files can be listed
  on their own: search, filter by type or character, open any of them.
- **Textures** — import, replace, rename, export and optimize — many at once, with a right-click menu.
- **Preview on Character** — the item worn with an outfit you set piece by piece (number and texture), standing or
  walking; Prev / Next step through the list.
- **UV page with AI** — the item's texture made on its UV layout.
- **Tattoos** — from a picture or drawn by AI, placed on the body in 3D.
- **Cloth Capture** (*Tools → Cloth Capture*) — pictures, GIFs or videos of clothing items, alone or worn, one or a
  whole pack, named by their number in game (as fivem-greenscreener names them); saved looks and camera angles,
  anti-aliasing up to Ultra.

### Hair Tool (BETA)

*Tools → Hair Tool* — hairstyles made from nothing, the way Unreal's MetaHuman grooms are made.

- **Paint where hair grows** on the character's head (hairlines Full, Receding, Top Only), plant guides and shape them
  in the view: comb, length, puff, smooth, cut and delete, mirrored left ↔ right.
- **Strands and cards** — thousands of strands grown round the guides (clumps, curls, waves, frizz, flyaways), then
  the cards the game draws, with their texture made of the strands. Six starts, from a buzz cut to very long or curly.
- **Export** as a hair for a clothing pack (`.ydd` with its lower levels, `.ytd`). The hair does not move in game.
- A beta: not tried in game yet.

### Nature Tool (BETA)

*Tools → Nature Tool* — trees, bushes, branches, stumps, logs, grass and rocks.

- **Grown from numbers or drawn** — a trunk from numbers or through points you place, branch levels, branches drawn
  by hand, pruning; 25 presets; bark, leaves, grass and rock pictures with colours of your own; a wind preview.
- **Exported for FiveM** — a resource with three levels of detail, collision and the textures, warned when a model is
  past the game's limits.
- **In the place of the game's trees** — an item can take the name of one of the game's trees, bushes or stumps, so
  every one of them on the map becomes yours.
- A beta: an exported oak was seen in game; much else was not.

### Weapon Tool

*Tools → Weapon Tool* (Ctrl+6) — add-on weapons saved as a resource ready to `ensure`.

- **Start from any game weapon** — its stats, components, animations and movement, under a name, slot and model
  of your own; or change a game weapon itself for every player.
- **Everything editable** — names, stats (with the game's value beside each), flags, components, animations,
  first-person camera per scope, the whole XML.
- **3D view with attachments** — clips, scopes, suppressors, flashlights and finishes put on; move the attach
  points (sockets) and save them into the model. *Tools → Weapon View* shows any weapon model this way.
- **Skins** — a finish made like the game's own (Platinum Pearl Deluxe): a picture, a colour, a skin pack's
  texture, or a model of your own; shared between weapons with the same model.
- **Checks** — warns about names that clash with the game's, missing animations, files too large, textures the
  game cannot load.
- **Save** — the resource with its metas, names, and an `INSTALL.md` for ox_inventory / qb-core / ESX, plus a
  give command for testing.

### Vehicle Tool

*Tools → Vehicle Tool* (Ctrl+7) — your server's vehicles, the model in 3D with its pages beside it; undo
for every change, backups before saving.

- **Sirens on any vehicle** — bare lights, or lightbars and lenses taken from the game's emergency vehicles,
  placed with the handle, mirrored.
- **Siren lights** — colours, 32-beat flash patterns, preview on the model, a siren set number no one else uses.
- **Mods** — every mod shop part tried on the car, upgrades, a mod kit of its own.
- **Liveries** — livery textures and livery mods, made from pictures, on the vehicle's UV template, by AI, or in
  the Image Editor.
- **Plates** — take a plate off, put the game's plate on, add a front or rear plate, move and turn it.
- **Vehicle, Handling and Colors** — names, engine sound (import a sound pack), class, flags, every handling value
  beside the game's, colour combinations.
- **Optimize** — the vehicle's textures compressed and capped (one vehicle went from 304 to 47 MiB).
- **Tools ▾** — *Check All Vehicles* (clashes, missing files, large textures — as a CSV), **New Vehicle from
  Game** (a game vehicle as a new one, with its mod parts renamed too), *Rename Vehicle*, **Export Vehicle Names**
  (Text, CSV, JSON or Lua), a probe that reads what the game has for your vehicles.

### Prop Tool

*Tools → Prop Tool* — models of your own made into props of the game.

- **Bring in** `.obj`, `.fbx`, `.gltf` / `.glb` with their pictures — several at once.
- **Ready for the game** — sized and stood up, the right shaders (solid, cut-out, glass, glowing), collision and
  draw distance.
- **Save** the files, or a **resource ready to `ensure`** with a command to place props in game (admins only).

### 3D Editor

*Tools → 3D Editor* — a first version: a model of the game edited the way Blender edits a mesh.

- **Open** a `.ydr` or `.yft` from a file or the Content Browser, or a house of the game from MLO Tools — then the
  changes go into the MLO's own copy of the house, and *Build* writes them.
- **Edit** vertices, edges and faces: move, turn and size them (typed numbers and snapping too), extrude, fill,
  delete, duplicate; add planes, cubes and cylinders; give faces one of the model's materials; undo and redo.
- **Collision** — the model's `.ybn` beside it, see-through in its materials' colours: its triangles edited like
  faces, its boxes, spheres and capsules moved, turned or deleted.
- For now the detailed model only: its far (LOD) models keep their old shape.

### AI (optional)

*File → AI Models…* — choose the models vEditor may ask; every AI feature is optional.

| For | Model | What you get |
| --- | --- | --- |
| Textures, tattoos, liveries | a picture model — OpenAI `gpt-image`, Gemini *Nano Banana* | a painted picture |
| Textures, tattoos, liveries | a model that writes — Claude, GPT, Gemini | a sharp drawing exactly on the UV layout |
| A part of a picture | either of the above | that part painted anew in the Image Editor |
| Animations | Claude, through Claude Code (or any assistant: copy the request, paste its answer) | keyframes, or changes to the animation open |
| Animations | **Kimodo** (NVIDIA), on your own computer | a whole motion from your sentences, with variations to choose from |

- **Claude** runs on your Claude subscription through [Claude Code](https://claude.com/claude-code), or with an API
  key. **OpenAI and Gemini** need an API key of your own.
- **Kimodo** needs no account and no key: install it from *File → AI Models…* — a large download (its text encoder
  alone is about 16 GB). Fast with an NVIDIA graphics card.

## Roadmap

What I plan to build next is in **[ROADMAP.md](ROADMAP.md)**: tools for making a whole new map of your own, the way
Unreal Engine does it — landscapes you sculpt and paint, spline roads with working traffic, buildings made from
module kits, and LODs so the map shows from far away. Its first part, *New World* (landscapes, painted materials,
grass, props and export to a FiveM resource), is being built and tried on a test server; it will come in a later
version. Bug reports and wishes are welcome under [Issues](https://github.com/vEditor-cmyk/vEditor/issues).

## Download and install

vEditor runs on **Windows 10 / 11 (64-bit)** with a graphics card that has Vulkan or DirectX 12, and needs **GTA V**
installed for everything that shows the game's files (it also opens without the game, for the tools that do not
need it). It is made for GTA V Legacy, the version FiveM runs.

1. Download `vEditor-<version>-win64.zip` from the
   **[latest release](https://github.com/vEditor-cmyk/vEditor/releases/latest)**.
2. Unzip it anywhere — it gives a `vEditor` folder — and run `vEditor.exe` in it. Keep the `mlo_presets` and
   `nature_presets` folders beside it: MLO Tools' library of materials, doors and props, and the Nature Tool's
   pictures of bark, leaves, grass and rock.
3. The first time, Windows may show **"Windows protected your PC"**: vEditor is not signed with a paid
   certificate, so Windows does not know it yet. Click **More info → Run anyway**.

<sub>To be sure the download is the one published here, compare its SHA-256 with the `.sha256` file on the release
page: in PowerShell, `Get-FileHash .\vEditor-<version>-win64.zip`.</sub>

**Coming from 2.x** — unzip vEditor 3 into a folder of its own (it is a different program; the old `veditor-api`
folder is not needed). The game and resources folders you chose in 2.x are found.

**Updating** — vEditor asks GitHub when it starts whether a newer version is out and tells you if there is one; it
never downloads or installs anything by itself. *Help → Check for Updates…* asks at any time, and has the tick that
switches the check at start off. Download the new zip and unzip it in place of the old folder: your settings, API keys
and caches are kept, since they are not in that folder. [CHANGELOG.md](CHANGELOG.md) says what changed.

**Optional extras**

- [ffmpeg](https://ffmpeg.org) — for MP4 / WebM captures and *Motion from a Video*.
- [Claude Code](https://claude.com/claude-code) — for AI on a Claude subscription.

## Good to know

- **Keep backups and try things on a test server first.** Not every feature has been tried in game yet.
- **The game's files are not changed** unless you edit an archive yourself — vEditor asks first and offers a backup.
- The 3D views are vEditor's own renderer: close to the game, not the game.
- *Help → Controls…* lists the keys of every view.

## Credits

- **[CodeWalker](https://github.com/dexyfex/CodeWalker) by dexyfex** — vEditor reads and writes the game's formats
  the way CodeWalker does, and it includes CodeWalker's `magic.dat` (unchanged). vEditor would not exist without
  it: thank you, dexyfex, and everyone who worked on CodeWalker. GTA V's encryption code it builds on is by
  Neodymium (MIT).
- Built in [Rust](https://www.rust-lang.org) with [egui](https://github.com/emilk/egui) for the window,
  [wgpu](https://wgpu.rs) for the 3D views and other open-source crates; the icons are
  [Material Design Icons](https://pictogrammers.com/library/mdi/). Their licences are in `THIRD-PARTY-NOTICES.txt`
  in the download. The video reader (Google's MediaPipe) and Kimodo (NVIDIA) are not part of the download; they are
  installed only if you choose to, under their own licences.
- vEditor is free to use; it is not open source.
- vEditor is a fan-made tool and is not affiliated with Rockstar Games, Take-Two Interactive or Cfx.re.
