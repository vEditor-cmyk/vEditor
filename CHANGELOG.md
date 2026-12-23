# Changes

What is new in each version of vEditor. Downloads are on the [releases page](https://github.com/vEditor-cmyk/vEditor/releases);
*Help → Check for Updates…* in vEditor tells you whether a newer version is out.

## 3.0.5 — 2026-12-23

Fixes and one new thing for *World → MLO*.

**New**

- **Move a prop of the map** — with *Select*, click a prop that stands on the map: it becomes one of the MLO's props where
  it stood, with the gizmo on it. There is no need to find its `.ymap` and copy it into your resource by hand. *Build*
  writes that `.ymap` without the prop; Delete or Ctrl+Z gives it back to the map.

**Fixed**

- The map's own door or window could stay in the way of yours, in vEditor and in game, though its collision was cut:
  the building's model had not been taken into the MLO, and nothing said so. vEditor now takes in every building your
  doors, windows and holes go through — when the MLO is opened, when one of them is moved or made larger, and always at
  *Build*. An MLO made with an earlier version is put right by opening it and pressing **Build** again. *Outside walls*
  turns off when the map's building is the outside of the MLO; tick it again in the Details if you want your own.
- **Cut Hole** on a building that had been built once before could cut the room's floor instead of the wall.
- Materials of the MLO could turn white and stay white while you worked.
- Players could walk through the walls of a room that lies lower than the MLO's origin, with *Outside walls* off. Press
  **Build** again to get the fix.
- With *Outside walls* off, the floor and the ceiling showed a little past the walls from outside.

## 3.0.4 — 2026-12-20

**Fixed**

- *Tools → Map Colours*: postal codes, texts and your own roads could show **under** the game's roads and buildings on
  the pause map, zoomed in, in some parts of the map ([#4](https://github.com/vEditor-cmyk/vEditor/issues/4)). Each
  map file keeps its buildings and roads in nine parts, and the game draws them in its own order; vEditor put all of
  a file's own marks into one part stretched over the whole file. Now each mark is cut along those parts and added to
  the part it lies in, after the game's roads, so it is drawn over them. **Build** your map resource again to get the
  fix.

## 3.0.3 — 2026-12-19

vEditor speaks eight languages now, the Cloth Tool makes clothes move, and two new tools are here as betas: the
Hair Tool and the Nature Tool.

**Languages**

- *File → Settings… → Language*: English, 简体中文 (Simplified Chinese), 日本語, 한국어, ไทย, Français, Español,
  Português. The window changes at once and keeps the choice for the next start.
- This first round translates the short texts: menus, buttons, tabs, headings, field names, lists and questions. Longer
  descriptions and many tooltips are still in English; they come in the next versions.
- What you type is never translated, and the files vEditor writes (Lua, XML, meta, README) stay in English.
- A translation you would put differently: a file `lang\<code>.json` beside `vEditor.exe` (for example `lang\th.json`,
  English text → your words) is read over the built-in one.

**Cloth Tool**

- **Duplicates…** (on the Clothing bar) — choose a folder of clothes you got, and every model in it is looked for in
  every pack your server starts, for both characters and every type, and in the folder itself. Each file is listed as
  new, already on the server (where, with its number in game) or twice in the folder. *Copy the New Models To…* copies
  only the new ones, with their textures and `.yld`; the folder you looked through is not changed.
- **Paint Cloth Physics…** (right-click an item) — paint which parts of an item move with the game's cloth and how far,
  hold parts still, and watch it swing on the character standing or walking.
- **Make Cloth** — the same page on an item that has no cloth yet: paint the parts that should move (a scarf's ends, a
  strap, a coat's tail) and vEditor makes the cloth for them and writes the `.yld` beside the model. A backup of the
  model is kept first; *Put Back the Model* returns it as it was. New — try it on a test server first.

**Animations**

- **Blend** takes any number of animations laid over a base, each with its own body parts — the head, the arms and the
  legs open into pieces (shoulder, upper arm, forearm, hand …) — each part mirrored on its own if you like, dragged into
  the order you want.
- **Walk Style** can be made from the multiplayer characters' own movement sets; *Another…* lists every movement set
  of the game, your resources and the `mods` folder.
- Characters in the views: a hair's shell is no longer drawn as black bars over the face, and clothes made of cloth
  follow the body instead of flying about.

**Hair Tool (BETA)** — *Tools → Hair Tool*

- Hairstyles made from nothing, the way Unreal's MetaHuman grooms are: paint where hair grows on the head, plant and
  comb guides (comb, length, puff, smooth, cut, mirrored), and vEditor grows thousands of strands round them and makes
  the cards the game draws, with their texture. Six starts from a buzz cut to very long and curly; exported as a hair
  for your clothing pack. The hair does not move in game. Still a beta: not tried in game.

**Nature Tool (BETA)** — *Tools → Nature Tool*

- Trees, bushes, branches, stumps, logs, grass and rocks — grown from numbers or along branches you draw, pruned by
  hand, with colours of your own and a wind preview; exported as a FiveM resource with three levels of detail and
  collision. An item can stand **in the place of one of the game's trees**, so the map's trees become yours. Still a
  beta: the oak was seen in game, much else was not.

**Installing** — unzip `vEditor-3.0.3-win64.zip` in place of the old folder (your settings are kept). It has a new
folder, `nature_presets` (the Nature Tool's pictures): keep it beside `vEditor.exe` like `mlo_presets`. As before: keep
backups, and try what vEditor makes on a test server first.

## 3.0.2 — 2026-12-12

Two faults of MLO Tools reported in [#2](https://github.com/vEditor-cmyk/vEditor/issues/2) are fixed, and vEditor tells
you by itself when a newer version is out.

**MLO Tools**

- **Edit in 3D Editor works again** ([#2](https://github.com/vEditor-cmyk/vEditor/issues/2)) — it worked in 2.0.3 and
  was switched off in 3.0.0 and 3.0.1. For a model you took into the MLO (*Take Into the MLO*): the button in its
  Details, or right-click it in the view. It opens as the MLO has it, with the faces you deleted there gone.
  - **Collision** on the 3D Editor's bar shows the MLO's collision files around the model, to edit together with it.
  - *Save* (Ctrl+S) puts the model and the collision back into the MLO as one undo step, and *Build* writes them into
    the resource. Save the MLO once before: the edited files are kept in its resource.
- **The mouse wheel over a menu or a list scrolls only that** ([#2](https://github.com/vEditor-cmyk/vEditor/issues/2)) —
  the view behind it no longer zooms. The same fix is in every mode of the World.
- *Back to the Model as Taken In* shows the model as it was right away.
- The search field of the material picker and of the Brush is easier to read, and so are the picker's buttons.

**Update notice**

- A few seconds after vEditor starts it asks GitHub once whether a newer version is out, and opens the
  *Check for Updates* window only when there is one. Nothing is downloaded or installed, and nothing about you or your
  files is sent. *Not This Version* hides that version; to switch the check off, untick *Check for updates when vEditor
  starts* in *Help → Check for Updates…*. 3.0.0 and 3.0.1 do not have this yet: they only look when you ask.

**Content Browser**

- **Props** — the details of a prop (size, LOD distance, where it is defined) are in a *Properties…* window now:
  right-click the prop, or Alt+Enter. The list has the whole height of the panel.

**Installing** — unzip `vEditor-3.0.2-win64.zip` in place of the old folder (your settings are kept). As before: keep
backups, and try what vEditor makes on a test server first.

## 3.0.1 — 2026-12-09

Paint the skin weights of your clothes, see the game's clothes in 3D before you add them, and the camera's mouse look
holds the cursor again.

**Cloth Tool**

- **Paint Skin Weights…** (new) — paint which bones each vertex of an item follows, the way Blender's Weight Paint
  mode works. Right-click an item that has a model (or use its tools in the Details) → *Paint Skin Weights…*. The item
  is shown on its character, standing or in Idle / Walk / Run / Sprint, coloured by the weight of the bone you chose
  (blue 0 → green → yellow → red 1).
  - Brushes Draw / Add / Subtract / Smooth with Weight, Radius (F), Strength (Shift+F) and six falloffs; X-Mirror
    paints the left and right bones together; Ctrl+click picks the bone that weighs most under the mouse.
  - A vertex always keeps at most 4 bones adding up to the full weight; *Normalize All* and *Clean* tidy the rest.
  - Undo / Redo per stroke (Ctrl+Z / Ctrl+Y); vEditor asks before closing with strokes not saved.
  - *Save* (Ctrl+S, in Edit Mode) first copies the file into the pack's `.veditor_backup` folder, then writes only
    the weights that changed. Lower LODs follow the highest one (a choice, on by default).
  - Not tried in game yet: try it on a copy of a pack first.
- **Add ▸ From the Game…** — the tiles show the items in 3D, and the item you point at is shown large in 3D: turn it
  with the mouse, alone or on its character, and click through its texture variations.

**Attach Prop**

- Rotate / Move, Local / World and Undo / Redo are on a bar over the view, as in the animation editor.
- Your own config line (*Copy Custom*) is written in a code editor with Lua colours and line numbers (*Edit…*); a
  field's button puts its `{name}` in where the cursor is.

**3D views**

- The Front / Back / Left / Right orthographic views show the grid standing upright behind the model.

**Fixed**

- **The camera's mouse look holds the cursor again** ([#1](https://github.com/vEditor-cmyk/vEditor/issues/1)) —
  while the right mouse button turns the camera in the World (every mode, MLO Tools too), the cursor is hidden and
  stays where it is. Before, it stayed visible, ran over the side panels and the look stopped.
- **New textures get the game's own header** — earlier versions wrote a new texture with a reference count of 0
  where every texture of the game has 1. The game may free such a texture while it is still in use, which is the
  likely cause of a crash we saw (the fix is not proven in game yet). Every `.ytd` vEditor writes now gets the game's
  header. A `.ytd` made by an older vEditor is mended when you open it in vEditor and save it again.

**What comes next**

The plan for the next big tool — building a map of your own with Unreal-style tools (landscapes, roads, modular
buildings, LOD) — is in [ROADMAP.md](ROADMAP.md). Its first part, *New World*, is being built and tried on a test
server; it is not in this release.

**Installing** — unzip `vEditor-3.0.1-win64.zip` in place of the 3.0.0 folder (your settings are kept). As before:
keep backups, and try what vEditor makes on a test server first.

## 3.0.0 — 2026-12-07

vEditor 3 is a new program with the same tools: written again in Rust as one native Windows program, with no web
view, no Python and no CodeWalker behind it. Most jobs are many times faster, and what it writes is the same.

**What is different**

- **One native program** — `vEditor.exe` draws its window itself on your graphics card (Vulkan or DirectX 12).
  2.x was a web page in Microsoft Edge WebView2 with a Python program behind it (the `veditor-api` folder); both are
  gone.
- **Faster** — the same jobs on the same files: opening the World 8.3 times faster, Check All Vehicles 30 times,
  Texture Batch's list of a folder 205 times and its Convert 25 times; reading a server's vehicles 1.2 times. How it
  was measured: [Performance](https://github.com/vEditor-cmyk/vEditor#performance).
- **The same results** — every tool was compared with 2.0.3 on the same files; where both write a file, vEditor 3
  writes the same bytes.
- **No CodeWalker needed for anything** — Export / Import XML, MLO Tools' *Build* and the Prop Tool used your own
  CodeWalker in 2.x. vEditor now writes and reads CodeWalker's XML itself, byte for byte as CodeWalker does.
- **A new window** — a menu bar, tabs for tools and files (drag them into order, right-click to close), the Content
  Browser (Ctrl+Space) and the Details of the tool in front on the right. Nothing is open at start: the Start page
  lists the tools, and Ctrl+1 … Ctrl+8 open the main ones. *Help → Controls…* lists the keys of every view.
- **Updates** — vEditor no longer looks for a new version when it starts: *Help → Check for Updates…* asks GitHub
  when you want to know.

**Installing**

- Unzip `vEditor-3.0.0-win64.zip` into a folder of its own and run `vEditor.exe` in it; keep the `mlo_presets`
  folder beside it. Do not unzip it over 2.x — it is a different program. The game and resources folders you chose
  in 2.x are found. Once you are happy with vEditor 3, the 2.x folder can be deleted.
- The first time, Windows may show *"Windows protected your PC"* (vEditor is not signed with a paid certificate):
  *More info → Run anyway*.
- `THIRD-PARTY-NOTICES.txt` in the zip lists the software vEditor is built with, and their licences.

**Not in 3.0**

- The Image Editor no longer opens `.psd` files (2.x opened simple ones): save a PNG from Photoshop instead, or keep
  layers in vEditor's own `.vimg`.
- *Settings → Appearance* — the window has one look.

As before: keep backups, and try what vEditor makes on a test server first.

## 2.0.3 — 2026-11-26

The Cloth Tool now lists every item of a pack, also the game's own ones it replaces, and the character preview can
be dressed piece by piece.

**Cloth Tool**

- **The game's own items a pack replaces are listed with its own** — after the pack's items, one group per type
  (*"Top · the game's own, replaced"*), each with the number it has in game and the collection it belongs to. A pack
  that brings its own `mp_m_freemode_01.ymt` (or another of the game's) with more numbers shows all of them; the note
  above the list tells how many each type has against the game's (for example *Top 16 → 127*). Before, only the
  pack's own addon items were listed.
- These items open in the Details and in the preview — where the pack has no file for a number or a texture, the
  game's own is shown. They are shown, not edited: their numbers belong to the game.
- The ♂ / ♀ counts beside a pack include these items (hover for added and replaced).
- **Find Number** on one of the game's numbers goes to the pack that replaces it.
- A pack's own props are no longer mixed up with files that replace the game's own props.
- Opened before the game was read, the Cloth Tool now reads the packs again once it is, so replacing packs are not
  missed.
- In a folder of packs, packs that only replace the game's clothes are listed too.

**Preview on Character**

- **Outfit** — a panel beside the character: the number in game and the texture of every other piece (hair, legs,
  shoes, hats …), *None* to take one off, *Take Off What Hides It*, *Plain Look*, *Take All Off*. It is the same
  outfit Cloth Capture uses, and Cloth Capture's outfit has the texture field too.
- **Prev / Next** — the item before or after in the list, on into the next type; the list and the Details follow.
- **More** — the item's menu, as a right click on it in the list.
- **Copy lines say the character** — *Male · Top 981*, *Male · Top 13 (pack)*, *Male · collection jbib 13*.

## 2.0.2 — 2026-11-22

The Content Browser now works with files the way Explorer does, the Vehicle Tool picks a vehicle at once even in a
very large pack, and vehicle names can be exported.

**Content Browser**

- **Delete, Copy, Cut and Paste** files and folders, many at once, on disk and inside archives. What is deleted from
  a fixed drive, and a file that a paste writes over, goes to the Recycle Bin.
- **Drag files and folders into another folder** — on the same drive or in the same archive they move, otherwise they
  are copied; hold Ctrl to copy, Shift to move. A move can be undone from its notice.
- **Rename in place** — F2 or right-click, in the row, the tile or the folder tree; open tabs follow. Names written
  inside `fxmanifest.lua` or a `.ytyp` are not changed for you.
- **Drag out to Explorer** (always a copy; files inside an archive are extracted first), and copy and paste between
  vEditor and Explorer.
- **Export Raw** — a file as it is inside an archive, as CodeWalker's *Extract Raw* gives it: a resource as a
  standalone file, other files decrypted. One file, many, or whole folders.
- The game's own files stay safe: its folder (all but `mods`) and the archives the game reads can be copied from,
  never deleted, moved or changed.

**Vehicle Tool**

- **Picking a vehicle is far faster** — in a pack of 566 vehicles a click went from about 3 seconds to about 0.2, and
  going back to a vehicle from 0.7 to 0.04. The row lights at once; what needs the model (Plates, Liveries, Sirens,
  Optimize) fills in a moment later. Quick clicks through the list no longer queue up.
- **Export Vehicle Names** (*Tools ▾* or right-click a vehicle) — every vehicle of the resource as Text, CSV, JSON or
  a Lua table, with its model, name in game, label and make. Choose whether to include vehicles the resource only
  changes.

**Cloth Tool**

- **View Files** on the note *"N files replace clothes of the game's own collections"* — the list of those files
  with their type, character, collection, item and size. Search, filter, double-click to open, right-click to show
  in Explorer or copy names and paths.

## 2.0.1 — 2026-11-20

More for clothing packs and texture dictionaries, the Optimize window back in full, and Cloth Capture's looks and
camera angles back.

**Texture dictionaries (`.ytd` tabs)**

- **Pick many textures** the way Explorer does — click, Ctrl / Shift + click, drag a box, Ctrl+A — and **right-click**
  for the menu: Import, Replace, Rename (F2), Export as PNG or DDS, Optimize, Edit in the Image Editor, Copy Names,
  Show in Explorer, Delete (Del). The same in a bar over the list.
- **Optimize several textures at once**; the file is written at once (the first copy kept in `.veditor_backup`, a
  file inside an archive asked about first).

**Optimize — the full window again**

- *Optimization Options* is back as it was: the texture's preview, its current format, change / auto-select the
  compression, mipmaps, power of two with its threshold, downscale by half or to a width and height (kept in
  proportion, the current size beside it), a warning before transparency is lost, and a size for each texture when
  several of different sizes are made smaller. The same window in texture dictionaries, the Cloth Tool and the
  textures inside a model.

**Cloth Tool**

- **Add Models → Male, Female or Both** — one import into both characters' collections (a collection the pack lacks
  is made, as *Copy to* does).
- **Textures** — pick many (click, Ctrl / Shift, drag, Ctrl+A) with a right-click menu; each row shows the name of
  the texture inside its file, its size and format; **Rename** gives that texture another name (the file keeps the
  name the game needs). The textures inside the model have the same list and menu.
- **Optimize, Replace, Add …** ask to turn Edit Mode on when it is off, instead of staying greyed out — also on the
  UV page after a picture was made.
- **"This model is there already"** is now a list by pack — the pack you are adding to first — each item with its
  number in game and whether it is the same model or the very same file.
- Fixed: after deleting some textures the others showed their old pictures until vEditor was restarted.
- Fixed: *Replace* on the UV page could put the picture into the wrong letter when an earlier texture had no file;
  a picture made by AI no longer gives way to texture *a* when the item is read again.

**Cloth Capture**

- **Look and Camera Angle are back** — shading (Wireframe, Solid, Material Preview, Rendered), character colour,
  lighting, background, floor grid, skeleton and anti-aliasing (up to Ultra, in the pictures themselves), with the
  built-in looks and camera angles and **your own saved ones** (★) — *Save Look…*, *Save Angle…*, *Delete*, FOV;
  double-click the view to go back to the chosen angle. The ones saved in 1.x are there again.

**Animations**

- **Search finds animations by name**, not only dictionaries — in the Animation Library and in every animation
  picker (Blend, Moveset, Characters, Cloth Capture).

**MLO Tools**

- A window's own frame, bars and board, and its glass, can each be given a material of their own (Paint, or *Made
  of* / *Glass* in its Details).

## 2.0.0 — 2026-11-17

A new vEditor: the same tools in a new interface — cleaner, quicker to start, with a smoother World — plus whole
animations made by AI on your own graphics card, a 3D Editor for the game's models, and more for MLOs. See the
[README](README.md#the-tools-at-a-glance).

**The new interface**

- **Rebuilt as a modern desktop app** — a new window and a new look (dark, light or as Windows is set: *View →
  Theme*) over the same engine that reads and writes the game's files.
- **Quick to start** — the World no longer loads by itself: open it from the Start page or *Tools → World* when you
  need it; every other tool is ready at once.
- **Tabs** — every file and tool in a tab of its own; the Content Browser along the bottom with browser-like tabs
  of its own (files and props), kept for next time.
- **A real code editor** — XML, Lua and meta files in the editor VS Code uses: find and replace, folding, and the
  line CodeWalker complains about marked.
- **Drop files from Explorer** onto vEditor to open them.
- Your settings stay: the game folder, the server's folders, API keys and caches of 1.x are used as they are.

**AI motion — NVIDIA Kimodo, on your own computer**

- Describe a motion in a sentence — or several in a row — and Kimodo makes the whole animation on your graphics
  card: no account, no key, nothing to pay. Variations to choose from; it can start from the pose of the animation
  you are editing, move through its keyed poses and follow its path. *Use This* adds it to the dictionary, ready to
  edit. Install it from *File → AI Models…* (about 21 GB).

**3D Editor (new — a first version)**

- Edit a `.ydr` or `.yft` the way Blender edits a mesh: vertices, edges and faces; move, turn, size, extrude, fill,
  delete and duplicate; add planes, cubes and cylinders; the model's own materials; undo. Its collision (`.ybn`)
  can be edited beside it. Open it from a file, from the Content Browser, or from a house of the game in MLO Tools —
  the changes then go into the MLO's own copy of the house. For now the detailed model only: its far (LOD) models
  keep their old shape.

**MLO Tools**

- **Tunnels and shafts** — tunnels drawn as a path (round, arched, box or horseshoe), shafts up to a manhole with a
  ladder to climb, chambers where they meet, water running along a channel.
- **Decals, pipes and steel** — stains, cracks, dirt and signs on any surface; pipes, ducts, conduit and cable
  trays with bends and fixings; ceiling grids, I-beams and trusses.
- **Secret doors** — a panel of any wall that slides open.
- **Points** — drag the corners and edges of a house of the game; doors **fit to the house's doorway** without
  being stretched.
- **Easier editing** — click a corner dot for its gizmo, copy a room beside another or to the storey above.

**Animations**

- The library also lists the `.ycd` files of your server's resources and of the game's mods folder.
- **Characters** — more characters in the scene, each playing its own animation in step, standing free or carried
  on a bone of the first; *Copy Lua* writes the lines for both.
- **Upper body (flag 49)** — *Auto* plays an animation the way `TaskPlayAnim` flag 49 does and says which flag your
  script needs.
- **Motion from a Video**, **Blend** and **walk styles** — a phone clip of a person made into an animation; two
  animations mixed by body part; walk styles of your own.

**Vehicle Tool**

- **Plates** — take a plate off, put the game's plate on, add a front or rear plate, move and turn it.

**Left out for now**

- The **Particle Tool** is not in this version.

**The download**

- The zip now holds `vEditor.exe` and a `veditor-api` folder — keep them together. The interface is shown by
  Microsoft Edge WebView2, which is part of Windows 11 (Windows 10 has it with Edge).

## 1.5.0 — 2026-11-01

The map of the radar and the pause map in colours of your own, houses built on a grid as in The Sims, and the
ground, grass, pools, ponds, waterfalls and rivers around an interior — see the [README](README.md#the-tools-at-a-glance).

**Map Colours — the radar and the pause map** (*Tools → Map Colours*)

- **Every colour of the map** — land, city blocks, main and minor roads, tunnels, railway, the water's depth bands
  and the open sea; click the map to find what a colour is. Presets: the game's colours, a few of vEditor's, and
  every Tailwind CSS palette, dark or light.
- **Hillshade** — the land shaded from the heights of the world's own ground (read from the game's collision) or
  from the game's heightmap: flat tones like a printed atlas, or smooth; one or two lights, how strong, how many
  tones, how thick the shadows are.
- **Zones** — areas you draw (the city, a beach, a desert) in colours of their own, each with or without the
  hillshade; the land between the city's blocks as *city ground*.
- **Under bridges** — the game shades a road where it passes under another. How strong the shade is; *Sharp* (one
  colour each side instead of the fade's streaks); *No shade if shorter* (short pieces under bridges drawn as road,
  long tunnels kept).
- **Zoomed far out** — the pictures the pause map and the radar show zoomed out are drawn anew from the map, with
  the zones and the hillshade, at the game's size or up to 2048 px (twice as sharp on the pause map).
- **Cayo Perico and Fort Zancudo** — their maps in the same colours. *Build* can add a client script that shows
  the military base (the game keeps it hidden on a FiveM server) and Cayo Perico's map, near the island or always.
- **Build** writes a resource ready to `ensure` (a progress bar, a message when it is done); **Export PNG** makes
  the whole map one picture, 1080p, 2K, 4K or 8K; **Ctrl+S** saves the colours (the tab shows * until saved).
- Seen in game on one server: the colours, the zones and the hillshade, zoomed in. Not yet seen in game: the
  pictures drawn anew for the far zoom, *Sharp* and *No shade if shorter*, the base and island script.

**MLO Tools — building as in The Sims**

- **Walls on a grid** — drag walls cell by cell, at 45° and on curves, full, half or knee high. Each cell is a
  piece: push it in or out, paint it, pick a whole row; rooms follow their walls. Floors painted a cell at a time.
- **Stairs** — straight, L, U and spiral, with railings; the floor above is cut open for them.
- **Roofs** (gable, hip, shed, flat), **fences**, **columns**, **window shutters**, **platforms** and
  **basements** (PgDn below the ground floor). *Ground floor at* lifts the whole house onto a foundation.
- **Materials** — the doors' leaves and six roof materials photo-real; a material of your own from a file or made
  with AI, repeating without a seam, with its normal map.
- **The outside** — fences, roofs and lamps outside the house are always built; *Outside walls* turns off only the
  house's own outside.
- Dragging is real-time (no rebuild until you let go), and *Build* no longer holds up the window.

**MLO Tools — the ground and water around it**

- **Ground brushes** as in Unreal Engine 5 — *Sculpt* (click raises, Shift lowers), *Smooth*, *Flatten*, *Ramp*,
  and *Paint* the game's ground with its own textures or the material library.
- **Grass** — the game's grass shown in the view; *No Grass* takes it away where you paint.
- **Pools** — the basin, a ladder, the water's colour. Swimming seen in game.
- **Ponds** (a circle or an outline, dug into the ground) and **waterfalls** (how see-through, colour, foam, flow,
  mist and splash). Seen in game.
- **Rivers** — click a line: the channel is dug and the water flows along it. Not yet seen in game.

**Animations**

- Meshy's motions (an SMPL-H skeleton) are put on the character with the right arms (its *L_Shoulder* is the upper
  arm) — tried with a real Meshy key.

## 1.4.0 — 2026-10-29

Interiors of your own drawn where they stand on the map, seats for sit scripts, pictures of clothes, a larger
Vehicle Tool, collision and materials for models — see the [README](README.md#the-tools-at-a-glance).

**MLO Tools — interiors of your own** (*Tools → MLO Tools*, Ctrl+Shift+M — the World's 🏠 MLO mode, Shift+4)

- **Draw an interior where it stands** — *🏠 MLO ▾ → New MLO…* and click the spot on the map. Rooms (a rectangle or
  any outline, L shapes too), walls of any thickness, floors, ceilings and storeys, stairs, blocks, doors, windows,
  doorways, lamps and props; materials painted on floors and walls, a part of a floor in another material. The gizmo
  moves, turns and sizes whatever is picked (W / E / R), or the whole interior; undo and redo.
- **A house of the game, opened up** — a door or window put in the wall of a house of the game's map cuts the house's
  model and collision; *Cut Hole* and *Delete Faces* take away what is in the way. The models and collision it
  touches are taken into the resource by themselves; the game's own files are never changed.
- **Doors and windows in three parts** — the hole, the frame and the door (or the panes), each with its own size;
  18 of the game's doors, or doors made to fit.
- **Presets** — doors, windows, lamps and materials, dragged from the Presets panel into the view. The materials
  were made anew for this version: photo-real wood, tiles, stone, brick, concrete, plaster and metal at their real
  sizes, laid to repeat without seams (made with OpenAI's picture model, then evened out and tiled by vEditor).
- **Build** (Ctrl+B) writes a FiveM resource ready to `ensure`, through the CodeWalker installed on your computer:
  the interior's `.ytyp` with its rooms and portals, its models, textures and collision, the ymap that places it and
  its `_manifest.ymf`. The *Problems* list says what would go wrong in game before you build.
- **Seen in game** on one server — an interior built inside a house of the game — and fixed from what was seen
  there: the map's occlusion boxes over the house hid the interior seen through a doorway (the build switches them
  off); the house's collision inside a room stopped the player (the build clears the map's collision inside the
  rooms); a portal of an L-shaped room faced the wrong way; from outside, the inside did not show through a window,
  and a shut door's frame was missing (this last fix not yet seen in game).
- Not done yet: a navmesh inside (pedestrians do not walk in), entity sets, mirrors; house models must be `.ydr`.

**New tools**

- **Interact Object** (*Tools → Interact Object*) — a bench, a chair or a sofa and its seats, for a sit script: one
  seat or a row (left, middle, right), the character placed on each with the handle, animations dropped onto each
  seat — one animation can have its own offset (a couch's and a chair's animations sit at different heights).
  *View Config…* gives the Lua table of models, offsets and animations, with an example script.
- **Cloth Capture** (*Tools → Cloth Capture*, or right-click items in the Cloth Tool → *Add to Cloth Capture*) —
  clothing items as pictures (PNG / WebP / JPG), GIFs, animated WebP or video: the item alone or on the character
  with an outfit you choose, one or a whole queue, named by their number in game (as fivem-greenscreener names them,
  or a name of your own). *Hide Bare Skin* leaves out the skin painted into an item (the legs under shorts); *Skip
  Files That Are There* carries on after a capture was cut short.

**Vehicle Tool**

- **New pages** — *Vehicle* (names and their text in game, engine sound, class, type, layout, flags, wheels),
  *Handling* (every value, grouped, with the game's beside it; flags as named boxes), *Colors* (the colour
  combinations, plates, lights) and *Optimize* (textures compressed, capped and put on the 4-pixel grid — one vehicle
  went from 304 to 47 MiB of graphics memory).
- **The pages are in the Details panel** — folds that open and close (several at once); each can open in a window
  of its own.
- **Tools ▾** — *Check All Vehicles…* (every vehicle of the server: kit and siren numbers that clash, missing files
  and names, textures — saved as a CSV), *New Vehicle from Game…*, *Rename Vehicle…* (its files, handling, game name
  and mod parts), *Make the Game Probe…* / *Load Probe Results…* (a resource that spawns vehicles in game and reports
  what the game has for them).
- **Engine sound** — *Vehicle → Engine Sound → Import…*: a ready-made sound pack (a folder, `.zip` or `dlc.rpf`) put
  in as a resource of its own or into the vehicle's, and given to the vehicle. Sounds are not made from `.wav` /
  `.mp3`.
- A kit number another vehicle uses has a *New Id* button; a livery mod made from a `_sign_` texture is named
  *Livery N* in the shop.

**Attach Prop**

- **Props of your resources and mods** — the search looks in the game, the server's resources folders and the
  game's `mods` folder (loose files and `.rpf` archives) — *Look in: Game / Resources / Mods* — and each row says
  where the model is. Models of a bought resource that FiveM's asset escrow locked are listed greyed with a 🔒: only
  FiveM can open them.
- **Local / World** — the handle's arrows and rings along the prop's own axes, or the scene's.
- **W / E** — move / rotate with the handle (it comes back if it was off).
- **Undo and redo** — Ctrl+Z / Ctrl+Y (and *Edit → Undo / Redo*): attaching and removing props, the handle, typed
  numbers, the bone, the rotation order, *Paste Numbers*.

**Models**

- **Collision** — *Collision: Hidden / Over the Model / Only Collision*: a model's collision, seen through it. *Edit
  Collision…* makes one for a `.ydr`: a box, a box per piece, its own shape or boxes of your own, with the game's
  material; moved, turned and sized with the handle, Alt+drag copies a box. *Save Collision* writes it into the model
  and names it in the resource's `.ytyp` (`physicsDictionary`).
- **🎨 Materials…** — every value of each shader (`specularIntensityMult`, `bumpiness` …) by the name and range the
  game's shader files give it, changed live in the view and saved into the model in place.
- **☀ Daylight…** — an interior's piece placed outside is black by day and fine at night (seen in game): its vertex
  colours are given daylight (*As at Night*, or *Brighter*).

**World**

- **Open** on the Details' *Placed by* and *Defined in* rows — the resource's map opened with the object picked, its
  `.ytyp`, or a copy of the game's file; for an interior, *Edit Interior*.
- **Prop Capture…** (*Tools*, or the Props list's *Pictures* button) — pictures of props from their front (PNG / JPG /
  WebP), the game's or the resources', some or all, into a folder of yours. The Props list shows them as
  **Thumbnails**, and takes one when you point at a prop that has none.
- **Flags as named boxes** — an object's flags field has a box per bit (*Bits*).
- **Props newer than your build** are orange in the 3D view, the Outliner, the Content Browser and the brush list.
- **Add to Folder…** on the Props list — props copied into a resource (model, textures, animations, archetype):
  props newer than your server's build, or a prop of another resource. A copy of a prop the game has is named
  `<folder>_<name>`: a copy under the game's own name made placed props show only now and then (seen in game).
  *Remove from …* (with the resource's name) takes them out again.
- **Make a Model of This Size…** for a map's prop placed with a scale — the game shrinks how such a prop looks, not
  its collision (seen in game): a copy of the model at that size, collision too, as a new file or over the
  resource's own model.

**Elsewhere**

- **Tabs in the Content Browser and the Props list** — like a web browser's: each keeps its folder, search, filters
  and pick; *+*, *Open in New Tab*, middle-click.
- **Normal maps in the Image Editor** — *Filter → 3D → Generate Normal Map…* makes one from a texture the way the
  game's are made (green down, blue white) and saves it into the same `.ytd` (`<name>_n`); *Flip Green* turns a map
  made for Blender or Unity.
- **AI pictures in the texture's shape** — a 1024 × 512 texture is asked for at 2 : 1 (OpenAI's gpt-image), or at
  the nearest shape the model makes (Gemini), not squeezed into a square.
- **Scene Props** in the Animation Library — a chair, a sofa or a table (the game's, or a model file) set down around
  the character with its collision, to pose and play an animation against.
- **The mouse wheel scrolls panels** — it no longer changes a list or a number box the pointer passes over (a number
  box or slider takes it once clicked into). *Settings → Mouse Wheel Changes Values* brings the old way back.

**Fixes**

- 1.3.0 did not start when a World tab had been left in Paths mode.
- The Weapon Tool's *Save* and the Vehicle Tool's Mods page (*Add New* livery) could close the program now and then.
- After a Build or *Reload Map* of a resource the World leaves out, far models no longer stand in for the map for a
  few seconds.
- A `.meta` with `--` in a comment is read (a vehicle was missing from the list); saving keeps a file's line ends.

Not tried in game by vEditor itself, except where it says *seen in game*: what the new tools write was read back by
CodeWalker's library.

## 1.3.0 — 2026-10-22

A prop maker, the city's lights at night, navmesh made anew, weapon sockets, clothes moved between components and
props — see the [README](README.md#the-tools-at-a-glance).

**New tools**

- **Prop Tool** (*Tools → Prop Tool*, Ctrl+Shift+P) — your own models (`.obj`, `.fbx`, `.gltf` / `.glb`) made into
  props of the game: sized to the game (its character stands beside the model for scale), stood upright, given the
  game's shaders and a collision (a box or the mesh itself, with a material), and written as `.ydr` + `.ytd` +
  `.ytyp` — or as a resource ready to `ensure`, with `/<pack>` to place a prop in game and `/<pack>_delete` to take
  it away (admins). Built through the CodeWalker installed on your computer.
- **Manifest (.ymf)** (*Tools → Manifest (.ymf)…*, right-click a resource, the World's *Map Files*, or double-click a
  `.ymf`) — makes the `_manifest.ymf` an MLO needs, from the resource's own ymaps, `.ytyp` files and collision: which
  `.ytyp` each map needs, its interiors and their collision, ticked in a list before anything is written. The file
  is the same, byte for byte, as CodeWalker makes from the same XML. A resource of copied game ymaps needs none, and
  is told so (*Take the .ymf Out*).
- **Code editor** — `.lua`, `.meta`, `.xml`, `.json`, `server.cfg` and other text files open in a tab of their own
  (double-click in the Content Browser, or *Open as Text*), coloured as in VS Code: folding, find and replace (with
  regular expressions), comment out (Ctrl+/), copy and move lines, matching brackets and tags, *Ctrl+S* to save —
  the file's encoding and line endings kept, a copy of it as it was in the resource's `.veditor_backup` the first
  time. *Edit Code (XML)* and the Weapon Tool's XML page use the same editor.

**World**

- **Night lights** — *💡 Lights*: the city as it is lit at night — windows and signs that glow, street lamps
  lighting what is around them, the far lights of buildings — each at the hours the game switches it on (with
  *☀ Timecycle*, the hour on the timeline). Click a light to see which object it belongs to; *Delete Light* takes it
  out.
- **Remove from Game…** — a building or an interior of the game's map taken out, with its far (LOD) models, the
  parts named after it and its lights. Undo works; *Save Removals* writes the changed files into a resource of their
  own, `veditor_removed` (add `ensure veditor_removed` to `server.cfg`). Not done yet: the building's collision
  stays, and a far model it shares with other buildings still shows it from afar.
- **Collision as the game has it** — where a DLC pack replaces an area of the base map, the base map's collision
  there is left out, as in game; before, both were shown and picked.

**Traffic paths and navmesh**

- **🧱 Rebuild Navmesh** (*🛣 Paths*, key 4) — drag a box over ground the game's navmesh does not fit (a map of
  your own, where buildings were taken away and the ground laid flat): the navmesh in it is made anew from the
  collision there, joined to the navmesh around it, and saved with the paths. Seen in game: a script's pet that
  stopped at the edge of such a plaza walked onto it after the rebuild.
- **The walkways brush paints the ground** — not a treetop or a roof under the pointer — and leaves alone polygons
  that float above the ground (the game's navmesh was made for its own map), saying how many.

**Weapon Tool**

- **The weapon with its attachments** — *View* on the General page, *View on Weapon* on the Components page, or any
  `w_…` model opened: a *Components* list beside the 3D view, one per attach point, puts clips, scopes, suppressors
  and finishes on. *Copy Lua* gives the line that gives you the weapon so.
- **Sockets** — the attach points (the `WAP…` bones) moved and turned with the handle or typed in cm / °; *Save
  Sockets* writes the model and the skins' copies of it — no Blender. *Keep Where They Are* moves a socket while the
  attachments on it stay put; *Move the Model on Its Socket* moves an attachment's own model instead (an iron sight
  that sits too far forward).
- **First Person** page — the first-person camera without a scope, with a scope, and with each scope its own
  (`FirstPersonScopeAttachmentData`, as the game's Mk II weapons have it).
- **Your own model in a skin** — Add / Edit Skin: each model has a *Model* button — a copy of the weapon's model, as
  before, or a `.ydr` of your own for the skin's body or one of its attachments, with its texture dictionary.
- **How many skins fit, as seen in game** — an attach point shows 10 skins whole, the 11th and 12th on the body only
  and none after the 12th; from the 8th attach point on, nothing shows on the weapon in hand. Skins are laid out by
  these rules (a skin that is in a good place is never moved), and the check and the weapon view say which skins
  are body only or not shown.
- Component names are matched whatever their case, as in game (no more false "no such component"); a component's
  model streamed by another resource of the same folder is found.
- The Weapon Tool's windows keep their size, splitters and column widths.

**Cloth Tool**

- **Change Type moves the model** — a component made a prop (horns made as an accessory, turned into a hat) or
  back: the model is put onto the bone the new type hangs from and given the shaders the game draws that type
  with; see-through and cut-out parts stay so. *Fit Model to the Hat* for props changed the old way. Seen in game:
  a converted hat shows on the head.
- **Copy / Move to the other character** — an item copied or moved from the female character to the male one (or
  back) with its textures and settings, into that character's collection of the pack (made if there is none).
- **Male blue, female pink** — in the item list, the packs, the number map and the tattoos.
- **The same model twice?** — adding models (your files, the game's clothes, copies) tells you when one is already
  in the pack (the same shape) or in another pack (the very same file), with its number in game: add it anyway,
  skip those, or cancel.
- The preview moves the parts of clothes whose files carry bones of their own made by other tools (a top's leg
  tape that stayed behind when the legs moved).

**Fixes**

- A `.ydd` opened from the Content Browser shows the drawable its list names.
- The "Overwrite?" question of an import comes up over the progress window, not behind it.

Not tried in game by vEditor itself: the Prop Tool, the manifest, removals and lights, sockets and the First Person
page, copies to the other character — what they write was read back by CodeWalker's library.

## 1.2.0 — 2026-10-17

Weapon skins — see the [README](README.md#weapon-tool).

- **Add Skin** (Weapon Tool → *Components*, or *Add Weapon ▾ → Skin for a Game Weapon…*) — a finish made the way
  the game makes its own (the Pistol .50's Platinum Pearl Deluxe): while it is on, the weapon and the clips,
  suppressors, flashlights and scopes you tick show copies of their models with textures of their own. No polygons
  added, no new weapon: the skin is one of the weapon's components.
- **A pattern, a colour, or a skin pack's texture as it is** — a picture repeated over the weapon or laid once over
  each side, keeping as much of the weapon's own shading as you like; or a texture made for the weapon put in
  unchanged (a `.dds` keeps its own data; several files at once, each on the texture it is named after).
- **Every texture its own choice** — the skin's, a file of yours (a clip can have its own), or unchanged; a 3D
  preview, the texture flat with its UV lines, *Save UV Layout…*.
- **Edit Skin** shows the skin as it is — its textures, kept unless you change one, and the choices it was made with
  (saved in the resource's `.veditor` folder).
- **Folders** — each skin's files in `stream/skin01`, `skin02` …, the weapon's own in `stream/default`.
- **One set of skins for several weapons** — select components (Ctrl / Shift), *Copy* / *Paste* them on another
  weapon or *Copy to Weapons…*: weapons of the same model wear the same skins, nothing is copied on disk.
  *Add Components…* lists the resource's own components beside the game's and takes several at once.
- **Ten skins to an attach point** — seen in game: from the 11th skin of one attach point on, the gun changed but
  its clip and suppressor did not. More skins go on further `gun_root` points; saving a resource that has more on
  one point lays them out again.
- **Attach points that share a bone stay apart** — saving a weapon used to merge them into one (the game's AP pistol
  has two on `gun_root`).
- **Textures the game can load** — Direct3D 11 refuses a compressed texture whose sides are not multiples of 4 (a
  2844 texture halved to 1422 — in game the model flickers). Optimize, imports and the Weapon Tool now put every
  compressed texture on the 4-pixel grid (1422 → 1424); the Weapon Tool's check marks such textures in a resource.
- **`.ytd` files in smaller pieces of memory** — textures packed into pages the way CodeWalker packs them, instead of
  one block rounded up to the next power of two (a 11 MB skin dictionary went from one 16 MiB piece to 10–12 MiB).
- **Weapon Tool check** — also marks more than ten skins on one attach point, and a component another resource
  defines (that resource has to start first).
- **Test command** — `/give_<resource> COMPONENT_…` gives you the skin's weapon with that skin on; `INSTALL.md` lists
  the skins with their files.
- Skins made with this version were seen in game on one server (a Kriss Vector, a Combat Pistol); the files were
  also read back by CodeWalker's library.

## 1.1.0 — 2026-10-16

Maps and interiors, edited where they are — see the [README](README.md#world-and-map-editor).

- **Interiors (MLO) edited inside** — the doors, furniture and walls of an interior are in its `.ytyp`, not in the
  ymap. *Edit Interior (ytyp)…* (on an interior picked in a map, or on any object of one clicked in the World) opens
  it in the World: move, turn, delete, copy or place its entities with the gizmo, listed by room — doors are most
  often on the portals. *Save* writes the `.ytyp` in place, by CodeWalker's rules for an interior's lists.
- **`.ytyp` files** — double-click one: its archetypes, and an interior's rooms, portals, entity sets and timecycle
  modifiers with every entity in them; what you pick is a form in the Details panel (names, distances, flags as
  named boxes, a time archetype's hours, an entity's place, turn, room …). Delete, copy, add an entity to a room,
  undo.
- **Map Files** in the World's Details panel — open a map and everything its resource is made of is beside the
  selection: its ymaps (with how many objects each holds), its `.ytyp` files edited right there, its collision,
  models and textures. Double-click an interior or a door to edit it in the World, a ymap to list its objects.
- **The objects of a map, by ymap** — the Outliner lists a map's objects by the ymap they are kept in (or an
  interior's by room), sorts them, and its right-click menu goes to, moves, turns, scales, drops, copies or deletes
  them.
- **Code (XML)** — right-click a `.ymap`, `.ytyp`, `.ymt` … → *Edit Code (XML)*: CodeWalker's XML of the file in a
  tab, to read and change; *Save* turns it back into the file (a mistake is shown at its line, nothing is written).
- **Collision viewer** — double-click a `.ybn`: its collision in 3D by material or by part, materials and parts to
  hide, *Show in World*.
- **Props and your game build** — the prop list leaves out (or marks) props that came with a game build newer than
  your server's (`sv_enforceGameBuild`, or the build chosen under *Map ▾*); placing one or saving a map with one
  tells you that players on that build will not see it.
- **Make a Model of This Size…** — the game draws an interior's entity at its model's own size, whatever scale it is
  given. This makes a copy of the model at the size you set — its collision too — adds it to the `.ytyp` and gives
  the entity that model.
- **Reload Map** — right-click a resource: its files read again from the disk and shown as they are now, without
  loading the whole world again. The folders of the path above the Content Browser's list have the same right-click
  menu as the folders themselves.
- Every file these tools write keeps a copy of itself as it came, the first time, in the resource's
  `.veditor_backup` folder (not streamed to players).
- Not tried in game by vEditor itself: the files were read back by CodeWalker's library.

## 1.0.0 — 2026-10-15

The first version published here. What it has — see the [README](README.md#the-tools-at-a-glance) for each tool:

- **Content Browser and RPF Explorer** — the game's archives, your server's resources and your own folders in one
  place; files read from the game directly, edited in archives and on disk.
- **XML, as CodeWalker makes it** — Export / Import XML for every type CodeWalker handles, through the CodeWalker
  installed on your computer.
- **Textures** — `.ytd` and the textures embedded in `.ydr` / `.yft`: import, replace, export, optimize, batch
  conversion of whole folders, models saved smaller.
- **Image Editor** — a Photoshop-like editor with layers, layer styles, filters and AI on a selection.
- **Models** — a model viewer with Blender-style controls, bones you can hide, vehicles with their liveries, UV
  pages for any texture.
- **World and Map Editor** — the game's map with your server's resources (only those `server.cfg` starts), new
  ymaps, your server's maps edited in place, interiors moved as a whole.
- **Traffic paths and walkways** — the roads the traffic drives on (`.ynd`) drawn and edited, sidewalks painted on
  the navmesh, saved as a resource.
- **Timecycle Editor** — the game's light, sky and fog for every weather and time, exported as a FiveM resource
  or sent to a running game.
- **Animations** — Animation Library (play, edit, import `.fbx` / `.bvh`, replace), Animation Capture, Attach Prop.
- **Cloth Tool** — clothing packs with their in-game numbers, edited in place; clothes taken from the game;
  tattoos.
- **Weapon Tool** — add-on weapons from any game weapon, saved as a ready resource.
- **Vehicle Tool** — sirens on any vehicle, siren sets, mods and upgrades, liveries and livery mods.
- **Scaleform (GFx) viewer**.
- **AI (optional)** — textures, tattoos, parts of pictures and animations, with the AI model you choose.
- **Update check** — tells you when a newer version is out; nothing is downloaded or installed by itself.
