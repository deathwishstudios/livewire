# Livewire  (v0.0.175)

A first-person raycasting engine written in Rust that draws the whole world as
ASCII glyphs in its own window. No terminal: true colour, thousands of cells,
real mouse capture and a locked 60 fps.

## Run

* **Windows:** double-click `livewire.exe` (nothing to install).
  `play.bat` does the same and rebuilds from source if the exe is missing.
* **Linux:** `./play.sh` (prebuilt binary in `bin/`).
* **macOS:** `play.command` builds it once (needs Rust from https://rustup.rs).
* From source: `cargo run --release`.

## Controls

| Key            | Action                                  |
| -------------- | --------------------------------------- |
| Hold `W`       | Move forward                            |
| Hold `A`       | Strafe left                             |
| Hold `S`       | Move backward                           |
| Hold `D`       | Strafe right                            |
| Mouse          | Look (up to 90 degrees up and down)     |
| `Space`        | Jump; hold to keep hopping (optional)   |
| `Space` again  | In the air, in the garden: start flying |
| `W` (flying)   | Fly where the camera points (up/down too)|
| `H`            | Show / hide the on-screen help          |
| Hold `L-Ctrl`  | Crouch; while flying, descend           |
| `L-Alt`        | Prone (press again, or jump, to stand)  |
| Hold `Shift`   | Run                                     |
| `E`            | Interact: doors, and pick flowers       |
| `Tab`          | Inventory (frees the mouse, rebindable) |
| `1`-`9`, `0`   | Use the item in hotbar slot 1-10 |
| Mouse wheel    | Pick the active hotbar slot |
| `F`            | Use the active hotbar item (rebindable) |
| `Esc`          | Pause menu (frees the mouse)            |
| Arrow keys     | Look (keyboard alternative)             |
| `M`            | Toggle minimap                          |
| `-` / `=`      | Larger / smaller ASCII cells            |
| `F11`          | Fullscreen                              |
| `B`            | Build mode, on your plot (rebindable)   |
| Menu > Exit    | Quit the game                           |

Field of view is 90 degrees. Keys are matched by physical position, so WASD
works on any keyboard layout, and held-key / Shift state is exact.

## Main menu (new in v0.0.04)

The game opens on a main menu: **Start game**, **Settings** and **Exit game**,
over a field of ASCII ripples. Rain drops fall by themselves, and moving or
clicking the mouse makes more. Settings opened from here work exactly like the
ones in the pause menu and `Back` returns to the main menu.

## Inventory (new in v0.0.04)

Press `Tab` (rebindable in Settings > Keybinds) to open the inventory. The world
freezes and the mouse is freed, like the pause menu. `Tab` or `Esc` closes it.
Select slots with the arrow keys or the mouse; `Enter` (or clicking the selected
slot) uses the item.

* **Lantern:** you start with one. Light it to throw warm light around you in the
  dark garden.
* **Flowers:** walk up to a wild flower in the garden, look at it and press `E`
  ("Press E to pick flower"). The flower disappears from the world and goes into
  your inventory, stacked by colour.

## Pause menu and settings

Press `Esc` to pause. The world freezes, the mouse is released and a menu
appears: **Resume**, **Settings** and **Exit game**. Use the arrow keys and
Enter, or just the mouse (hover, click, wheel). `Esc` goes back one level and
finally resumes. Losing window focus pauses the game too.

* **Settings > Keybinds:** every action can be rebound. Select one, press the
  new key (`Esc` cancels). If the key was already used, the two actions swap
  keys. `Reset all to defaults` restores the original layout. `Esc` itself is
  reserved for the menu.
* **Settings > Control options:** hold-versus-press switches, each showing the
  key it applies to (for example "Hold L-Ctrl to crouch" or "Press L-Ctrl to
  crouch / stand"):
  * **Crouch:** hold the key, or press once to crouch and again to stand.
  * **Prone:** press to go prone / stand, or hold to stay prone.
  * **Run:** hold the key, or press once to run until you stop moving.
  * **Jump:** hold to keep hopping, or one jump per press.

Your choices are saved in `livewire_settings.txt` next to the program
(a few lines of plain text, nothing personal) and loaded next time. Delete the
file to go back to the defaults.

## How it draws

* Every material has its own set of ASCII characters (stone, brick, moss,
  bark, leaves, petals, rock, grass, dirt, clouds ...), sorted by how much ink
  each glyph really covers. Brightness picks the glyph and an ordered dither
  mixes neighbouring glyphs into texture. Outlines and strong lines use
  direction-following edge characters (`| - / \\`).
* The screen is a grid of 8x8-pixel ASCII glyphs (160x90 cells in the default
  1280x720 window, more when the window is larger). Smaller cells = more detail.
* Every cell casts its own 3D ray, so perspective and the 90 degree up/down
  look are exact. Walls use a grid DDA; doors are swinging line segments
  intersected analytically; floor and ceiling are planes.
* Only what a ray actually reaches is shaded. The minimap is built from those
  same hits, so it shows only the places you have actually seen.
* Rendering is split across all CPU cores and paced to 60 fps.

## The garden and flight

(Rooms 1-7 are open-air now too, see above.) Room 8 is a large open-air garden (22 x 17 tiles) behind the store room, and it is
night there: grass,
a dirt path, six trees, bushes, rocks and flower clusters, a night sky with clouds
a moon, stars and fireflies, moonlit haze and tree shadows. It is enclosed by tall rock walls.

Tap `Space` for a single jump, or hold it to keep hopping. While you are
already in the air in the garden, press `Space` again to start flying:

* `Space` rises, `L-Ctrl` descends, and with neither held you hover.
* Hold `W` to fly in the direction the camera faces: look up to climb, look
  down to dive. `S` flies backwards, `A` / `D` strafe, `Shift` goes faster.
* Touching the ground ends the flight.

Indoors the ceiling stops you, so there is no flight there.

## Torches and local lighting (new in v0.0.05)

Twenty torches stand in the corners of the dungeon rooms. Each one is a real
point light: it flickers, glows in the air around its flame, and warmly lights
the walls, floor and ceiling it can actually see, fading out about 6 tiles away.
Walls block the light (a torch lights its own room, not the room behind the
wall) and doors do not. This is on top of the normal soft light around the
player, so nothing gets too dark. Torches are defined in `Map::build()`
(`b.torch(x, y)`); lights live in `Map::lights` and are applied in
`apply_torches()` in `src/render.rs`.

Torch flames (v0.0.06) are drawn as real fire, not blobs: an animated flame shape
that is wide and hot at the base, tapers to a flickering tip, sways and breaks
into licking tongues. It has a white-yellow core, an orange body and red edges,
and its own fire glyph set. Each flame always faces the player, so it looks like
fire from every side. See `flame_heat()` / `flame_surf()` in `src/render.rs`.

## The open-air level (v0.0.07)

The whole level is now open to the night sky: no ceilings. The rooms and the
winding hallways have grass floors, the walls are high, and a thin growth of greenery climbs the lower parts of the
walls in strands. Wild flowers grow along the paths and in the rooms and can be
picked. It is a little darker away from the torches (moonlight only), so the
torch light pools stand out. Torches are also placed along the garden path.

Interact prompts ("Press E to interact") show whatever key you bound to
Interact. The main menu has dark plates and brighter option colours so it is
easy to read over the ripples.

## Walls, doors and flowers (v0.0.08)

Every wall in the level, dungeon and garden alike, is now the same tall natural
rock, with thin greenery climbing its lower part. Walls are far too tall to
fly over. Doors are a normal door height (1 tile, about head height plus a
little), with solid stone above each doorway. Flowers are real flower size, well
below the knee, so they no longer reach the player's chin; trees, bushes and
torches keep their sizes.

## Hotbar, apples and health (new in v0.0.09)

- Ten hotbar slots at the bottom centre. The mouse wheel picks the active slot
  (wraps around) and `F` uses it. The number keys `1`-`9` and `0` use their own
  slot directly, without changing the active one.
- An item that runs out (the last apple eaten) leaves the hotbar by itself.
- The health bar sits above it. You start at half health (50 / 100).
- Apples lie on the grass around every tree. Walk up, look at one and press
  `E`. Use an apple from the hotbar with `F` to heal 20 health.
- Open the inventory (`Tab`) and drag items onto the hotbar. Drag a hotbar slot
  onto another to swap, or drag it away to empty it. With the inventory open,
  pressing a number key also puts the selected item on that slot.
- The controls panel keeps clear of the hotbar (the hotbar rises above it).

## Comfort tweaks (v0.0.10 / v0.0.11)

- The "Press E to ..." box is much smaller.
- Torch flames are bright but have a warm yellow centre instead of a white-hot
  one. The lit area is unchanged.
- Apples are shaped like apples: wide shoulders tapering to the base, a stem and
  a leaf, with red and yellow streaks.

## Brightness and contrast (new in v0.0.12)

Esc > Settings > Display. Two sliders from -10 to +10 (0 = unchanged): Left /
Right change them, Enter steps up and wraps, clicking the left or right half of
a row lowers or raises it. The picture behind the menu stays bright on that
screen so you can judge the result live. Values are saved in
`livewire_settings.txt` next to the exe.

## Interaction priority and a smaller hotbar (v0.0.13)

- Doors and apples always win over flowers for the "Press E" prompt, so a
  flower in front of them no longer blocks them. Flowers also need a more
  direct look to be targeted.
- The hotbar and health bar are smaller.

## Hotbar keys (v0.0.14)

Number keys now use their slot's item directly instead of selecting it. The
wheel and `F` work as before, and used-up items empty their slot.

## More graphical detail (v0.0.15)

- **Finer cells.** Glyph cells can now be 4, 5, 6, 8, 12, 16, 24 or 32 pixels
  (`-` / `=` step through them). Below 8px the font is resampled so shapes
  stay readable and shading comes from glyph density, like the reference shots.
- **Automatic detail.** See "Performance" below.
- **Brick walls** with mortar, relief, per-brick colour, chipped bricks and
  patchy moss, fading to an average colour at a distance.
- **Sky:** layered clouds lit from the moon's side, a hazy mountain ridge on
  the horizon (visible when you fly above the walls) and dim fields below it.

## Torch shadows (new in v0.0.16)

Torches now cast real shadows. For every lit point the renderer traces a ray
to the flame and checks walls, doors, trees, bushes and rocks on the way, so a
tree trunk throws a long shadow away from the nearest torch and the far side of
pillars stay dark. The ray aims at a slightly different spot on the flame per
cell, which gives soft, dithered shadow edges. Tiny things (flowers, apples,
torch posts) do not cast shadows, and the player's lantern does not either.

Turn them off in Esc > Settings > Display > "Shadows from torches" (on by
default, saved with the other settings). Off is a bit faster on weak machines.

## Livewire, the Hub and The Apartment (new in v0.0.26)
- The title screen now shows the game's name, **Livewire**.
- **New Game starts in The Apartment** (the Hub): a dark, cluttered 1-bed / 1-bath home. Curtains are shut; only a few lamps are lit.
- (Changed in v0.0.137: the computer is just a computer for now. The **front door stands open** with its red portal behind it, and it leads into **Port 80**, the first town. The test environments are picked at Port 80's **test gate**. See the v0.0.137 section.)
- The chair/man, bed, curtains and clutter are scenery only.
- **Inventory starts empty**, lantern included. The lantern is now a pickup in the Firefly Room (the clearing at the end of the dirt path) in The Garden, near the return portal.
- Saves now remember the current environment, the door state, the lantern and the Apartment's explored map. Older saves still load (they open in The Garden with the lantern).
- Starting rings are no longer given, so equipment testing needs rings placed somewhere.
- The Apartment is expensive to draw with many lamps in view; if frames drop, use a larger cell size or Auto detail.

## Cleaner apartment shading (v0.0.28)
- **The black speckle**: the ceiling light fittings added in v0.0.27 cast shadows onto the ceiling and walls around their own lamp, which showed up as scattered black cells. Ceiling fittings no longer cast shadows.
- Indoors, outline glyphs are no longer drawn for brightness changes on one smooth, same-material surface (tile grout, mould, stains). They still mark object silhouettes and creases.
- Dark apartment surfaces keep a minimum glyph density with no blank cells, softer dithering, and a background tint lifted towards the glyph colour, so dim areas read as dim texture rather than dots.
- The ceiling uses a slightly denser glyph set.

## Real shapes for props (new in v0.0.27)
- The engine gained five new solid shapes besides spheres and boxes: tapered cylinders (bowls, bottles, cups, lamp shades, pots), tapered boxes (takeout cartons, sofa cushions), round-ended limbs (arms, legs, pipes, taps, handles, cords), and tilted ellipsoids and boxes (torso, head, chair back, toilet lid).
- The Apartment was rebuilt with them: the toilet (cistern, lid, flush handle, oval bowl with seat and dark water, lid standing up), the bath (hollow shell, rounded rim, murky water, taps, shower pipe and head, rod with a pleated mouldy curtain), the vanity (panelled doors, vessel basin, swan-neck tap, cracked mirror), the washers (porthole, knobs), the stove (burners, pot, oven window), fridge handles, wall cupboards, sofa cushions and arm rolls, coffee table legs, curtain pleats on rods, trainers, trousers and shirts instead of blobs, bottles with labels, lidded cups, takeout cartons with flaps and wire handles, tied bags with ears.
- The man in the chair is now a body: hips, belly, chest, shoulders, neck, a thrown-back head with jaw, nose and ears, arms hanging over the armrests with fingers, thighs, shins and feet. The chair has a five-star base on castors, a bucket seat, a tilted back with wings, a head cushion and padded arms. The cord is now smooth round-ended pieces.
- A bounding-sphere test skips the exact test for these shapes when the ray cannot reach them, so the extra detail costs about nothing: the frame time of the heavy bedroom view is unchanged from v0.0.26.

## Sound (new in v0.0.33)

Everything you hear is made on the fly from noise and sine waves; there are no sound files in the game.

- **The Apartment:** a low room tone with the odd settling creak and a distant thump from somewhere in the building; the fridge's compressor humming on and off; fluorescent tubes buzzing and flickering, bare bulbs humming; the PC's fan; slow drips from the bathroom and kitchen taps.
- **The Garden:** wind in gusts with leaves hissing, crickets all around, and an occasional glassy chime for the fireflies; every torch roars and crackles.
- **Portals:** a low, uneasy hum that grows as you walk up to one.
- **Effects:** footsteps that change with the floor (boards, lino, grass, dirt, stone), quieter when you crouch or crawl, a heavier thud when you land; doors creak open, thud shut and rattle when locked; a rustle for picking things up and a clink for the lantern.
- Sounds come from where they are: they fade with distance, pan left and right as you turn, and get muffled by walls and shut doors.
- **Settings > Sound:** sound on/off, master / ambience / effects volume, and a switch for each of seven layers (room tone, lights and machines, drips, wind, crickets, torches and portals, footsteps and doors), so you can solo or silence any of them.
- **Windows** plays through the standard wave-out device. **Linux** pipes the sound to `paplay`, `pw-cat` or `aplay`, whichever is installed (PipeWire and PulseAudio systems have one). If no output can be opened the game just stays silent.
- `livewire --audio-wav out.wav 12 15 2.5 90 [--garden] [--events] [--layers N]` renders what you would hear at a spot to a WAV file.

## Saves carry over between versions (new in v0.0.32)

- Saves written by v0.0.31 or later keep loading in every later version. Each save now records its format and the game version that wrote it (`format 2`, `game v0.0.32`). Later versions only add lines to a save, so anything they do not find takes a safe default, and anything this version does not know is ignored.
- If the world changes between versions, the save still loads: picked-up things that no longer exist are skipped, a map that changed size only forgets what you had explored of it, and if the spot you saved in is now inside a wall you start from the beginning of that place instead.
- Saves from v0.0.30 and earlier are "legacy" and are refused with a clear message. A save from a newer game than the one you are running is also refused ("update the game").

## VR headset, cable routing, portal frame removed (new in v0.0.31)

- The Garden's return portal has no frame any more; it is just the taller glowing doorway shape.
- The man in the chair wears a clear, steady VR headset (pale front plate with a glowing band, camera lenses, straps and a rear battery pod). It does not glitch; only his body does.
- His cable now leaves the back of the headset, runs up over the head cushion and down behind the chair (not through it), and plugs into the back of the PC tower. The tower sits a little further from the wall so its rear is reachable.

## Livewire naming, doors, portal, shading (new in v0.0.30)

- Everything is now called Livewire: `livewire.exe`, `play.bat`, the Linux binary, and the settings and save files (`livewire_settings.txt`, `livewire_save.txt`, `livewire_autosave.txt`). Saves and settings from older builds are not picked up; copy their contents across by renaming the files if you want to keep them.
- Doors are four-panel doors: a framed door with bevelled panels, two hinges, a brass lever on a backplate and a keyhole.
- The red portal in The Garden is taller and narrower (no frame, just the glowing doorway shape).
- Shadows indoors no longer flicker cell by cell in the half-shadow, which read as dead pixels (the PC tower, desk underside). Indoor shadows are now clean-edged.

## The man in the chair is torn static (new in v0.0.29)

The seated man used to be about 40 separate shapes, which cost frames whenever he was on screen. He is now five thin sheets whose outline is cut away by the renderer into torn red and pink vertical streaks, in the style of a glitched, half-deleted figure. Most of him is simply not there, so there is very little to draw and very little to make out. The cord and chair are unchanged.

## Saving and loading (new in v0.0.25)

- **Main menu:** *New Game* and *Load Game*. Load Game lists two slots with a one-line summary (time played, health, apples); an empty slot says so.
- **Pause menu (Esc):** *Save and Exit* writes your game and quits. *Exit without saving* is the old Exit.
- **Autosave:** Settings > Autosave sets how often the game saves itself while you play (Off, 30 seconds, 1, 2, 5 or 10 minutes; default every 2 minutes). Nothing is saved while paused or at the menus, and a "Autosaved" note flashes in the corner.
- **Two slots:** *Saved game* (from Save and Exit) and *Autosave* are separate files, so an autosave can never overwrite a game you saved yourself. Load either one.
- **What is saved:** where you stand and look, health, the inventory and hotbar, what you wear, which apples and flowers are picked, the doors, the explored map and play time. Settings and keybinds are separate (`livewire_settings.txt`).
- Files are plain text next to the game (see "Saves carry over between versions"): `livewire_save.txt` and `livewire_autosave.txt`. Delete them to clear your saves. A damaged or edited-wrong file is refused with a message instead of being half loaded; a save that puts you inside a wall puts you back at the start.

## Equipment (v0.0.24)

The inventory (Tab) now has two tabs, **Items** and **Equipment**: click them, or press Q / E. The Equipment tab shows eleven slots laid out like a body: Back, Head, Neck / Weapon, Body, Offhand / Gloves, Legs (pants), Ammo / Ring, Boots.

- You start with a **Copper Ring** and a **Silver Ring** in your bag (they show up in the Items grid like any other item).
- **Equipment tab:** arrows (or a click) pick a slot. The right side shows what is worn there and a list of bag items that fit it. `[` and `]` (or a click) choose one, **Enter** (or clicking the chosen row again) puts it on, swapping the worn one back into the bag, and **U** / Backspace (or clicking an occupied slot again) takes it off.
- **Compare:** below the list, "IN BAG" is shown side by side with "WORN". On the Items tab, selecting a piece of gear shows "SELECTED" next to "WORN" for its slot, and Enter swaps. There are no stats yet, so the comparison says so; every item already has a stat list, and differences will show in green (better) / red (worse) once items have numbers.
- Gear can sit on the hotbar (using it puts it on); it leaves the hotbar when worn.
- Debug: `--shot ... inventory equipment [worn]` and `... inventory gear [worn]` show the two screens.

## Dash / dodge (v0.0.23)

Hold a direction (W/A/S/D, any combination) and **tap Left Shift** (press and let go within about a fifth of a second) to dash a couple of tiles that way. Holding Shift is still run. While you dash, and for a moment after (0.4 s), you are **invincible**: the health bar's border turns cyan and shows DODGE. There is a short cooldown (about half a second) between dashes. Works on foot and in the air; dashes stop at walls.

Notes: the tap is recognised when the key comes back up, so the dash starts the instant you release. With "Run: press to toggle" (Options) Shift keeps toggling run and there is no dash. Nothing in the level deals damage yet, so you will see the DODGE indicator but not a difference in health; the rule is in place for when enemies or hazards arrive.

## Auto detail fixes and frame diagnostics (v0.0.22)

- Auto no longer over-reacts: it ignores the frame rate for the first 150 frames after start-up (and 60 after a resize), only acts on a low fps when drawing costs more than 6 ms, and models ~3 ms of each frame as fixed cost, so it can find its way back to finer cells instead of sticking at the coarsest size.
- The stats line now reads `(wait .. upd .. idle .. gap ..)`: time getting a buffer from the display, game update, time asleep in the frame pacer, and time between frames that none of those explain. If fps is 30 while drawing takes ~14 ms, `gap` shows where the missing time goes.

## Auto detail is a switch (v0.0.22)

Settings > Display now has **Auto detail** On/Off. On (the default) lets the game pick the glyph cell size from how fast frames come. Off keeps the size set by the Detail slider (or the - / = keys); moving the slider or pressing - / = turns Auto detail off by itself. Settings saved by older versions with a pinned size stay pinned.

## Auto detail watches the real frame rate (v0.0.21)

A Linux tester saw 30 fps while the stats said the frame drew in 13-14 ms: presenting a frame waits on the display, and a frame that just misses 16.7 ms snaps down to 30 fps. Auto detail used to look only at draw time, so it never reacted.

- Auto now also steps to bigger cells when the measured frame rate stays under 50 fps (and waits about 45 frames after any size change before judging).
- The stats line shows `(wait N)`: milliseconds spent getting the next buffer from the display.
- Settings > Display has **Auto detail favours speed** (Off by default): steps coarser sooner and finer later.
- The "Faster shadows" menu switch from v0.0.20 is gone: it gave no measurable speed-up and some shadows looked worse. (`--fastshadows` still exists for `--shot` / `--bench` only.)
- `--bench W H X Y [degrees]` starts at a given spot and heading.

## Lights and fireflies cost less (v0.0.19)

Pixel-identical to v0.0.18, with less work wherever there are light sources:

- Each cell only tests the fireflies that can actually reach it on screen, not all 44.
- A torch shadow ray stops at the first thing in the way.
- `--bench W H X Y` now accepts a start position, so garden views can be timed.

## Faster rendering (v0.0.18)

Same picture, less work per frame (helps every platform, most on many-core CPUs):

- Threads now pull small groups of rows from a shared queue, so a slow part of the screen (sky, shadowed torch light) no longer leaves other threads idle.
- The sky skips mountain and cloud noise wherever it cannot show.
- Torch shadow rays are skipped where the light is too faint to matter.
- Glyph blending uses a multiply instead of a division per pixel.
- Auto detail is covered by a test (it steps coarser under sustained slow frames). If a size is pinned with - / =, Auto no longer adapts; set Display > Detail back to Auto.

## Performance (v0.0.17)

If the game runs below 60 fps on a machine:

- The game now starts at 8px cells and times every frame (drawing plus handing
  the picture to the window system). Slow frames step to coarser cells within
  a third of a second. Finer cells are only tried after a few seconds of clear
  spare time, and only if the predicted cost still fits, so fast machines end
  up with fine cells and slow ones never get stuck at an unplayable size.
- Settings > Display > "Detail (cell size)" pins a size (or returns to Auto).
  `-` / `=` do the same. Shadows can be switched off there too.
- The stats line (top right) now shows `fps  draw+present ms`. If the second
  number is large the window system is the bottleneck (try a smaller window);
  if the first is large, use a coarser cell size.
- Per-frame buffers are reused and frames are drawn from the window's redraw
  event with a `pre_present_notify`, which is what Wayland expects.
- `livewire --bench 1920 1080` prints the cost of every cell size, handy
  for bug reports.

## The level

Seven indoor rooms of different sizes joined by one-tile hallways, with a winding
route and a loop. Every doorway has a door: walk up, "Press E to interact"
appears in the centre of the screen, press `E`, and the door swings on its
hinge away from you. A door will not close on you while you stand in the
doorway. The level is built in `Map::build()` in `src/map.rs`.

## Project layout

```
Livewire/
  Cargo.toml
  src/
    main.rs     window, 60 fps loop, HUD, headless --shot / --bench modes
    input.rs    raw keyboard state
    keys.rs     rebindable actions, hold/press options, settings file
    menu.rs     main menu (ripples), pause menu, keybinds and options screens
    changelog.rs  every version's changes, shown by F on the main menu
    stalls.rs     the Colosseum market stalls' screens (shops, dummy controls)
    skills.rs     the 18 skills, the XP curve (75% of OSRS's) and their unlocks
    dummies.rs    training dummies: settings, movement, strikes, figure; the ornate apple
    inventory.rs  Tab inventory: lantern, apples, picked flowers, drag and drop
    hotbar.rs     hotbar and health bar
    (map.rs also holds the torch lights; render.rs applies them)
    mouse.rs    raw mouse look
    player.rs   movement, wall sliding, jumping, head bob
    map.rs      tiles, materials, swinging doors, level builder
    render.rs   raycaster, ASCII shading, glyph drawing, minimap
    sys.rs      Windows timer precision
```

## Debug helpers

```sh
cargo run --release -- --shot out.ppm 1280 720 4.5 5.5 0 0 1   # w h x y angle pitch cellscale [--open]
cargo run --release -- --shot title.ppm 1280 720 --title --time 5   # main menu
cargo run --release -- --shot inv.ppm 1280 720 inventory            # inventory screen
cargo run --release -- --shot apple.ppm 1280 720 --at-apple --apples   # apple + hotbar HUD
cargo run --release -- --shot night.ppm 1280 720 30 28 90 5 1 --time 3 --lantern
cargo run --release -- --bench 1920 1080                       # ms per frame at each cell size
cargo run --release -- --shot hi.ppm 1920 1080 31 36.5 -30 8 4   # ... last number = cell px
```

If the Windows build ever fails to start, it writes `livewire_crash.log`
next to the exe. Run `cargo test` for the level and door tests.

## Sound tuning (new in v0.0.34)

The sounds were checked with an AudioSet sound-event classifier (PaSST) run offline on the game's rendered audio. It is a rough proxy for what a listener would call each sound, not hearing.

What changed: footsteps are now noise-based heel-and-toe strikes with a texture per ground (no pure tones); the creak is a wavering sawtooth through a sliding resonance; drips are rising "plop" bubbles; pickup rustle is crinkly noise; the fridge hum wobbles with a rumble underneath; the PC fan has stronger blade harmonics; the room tone has more low mains hum; torch pops are denser with a heavy-tailed size mix.

What the classifier said afterwards: fridge now reads as hum / mains hum / vehicle instead of a pure sine; torches read as crackle (weakly); the garden still reads as insects/crickets/outside. Footsteps, doors, the fan and the wind are still not labelled as footsteps, doors, fan or wind - synthetic one-shots mostly read as "sound effect". Trust your own ears over this.

## Directional audio and softer wind (new in v0.0.35)

- **Directional audio** (Settings > Sound > "Directional audio"; off by default from v0.0.36): positional sounds (fridge, PC fan, lamps, drips, torches, portals, doors, pickups, footsteps) use binaural cues - the far ear hears the sound up to about 0.66 ms later, quieter and duller (head shadow), and sounds behind you lose their top end so front and back can be told apart. Best on headphones. Off gives the old plain left/right panning. The wind, crickets and room tone stay as a stereo bed around you.
- **One sound switch:** the per-layer toggles are gone; "Sound" is the single on/off and the three volume sliders are unchanged. Older settings files still load (the old layer line is ignored).
- **Wind** is quieter, slower and steadier.
- **No frogs indoors:** the odd croaking indoors was the house/door creak. The house now settles with a few soft wood knocks, and the door creak is higher and less croaky. Garden-only sounds (crickets, fireflies, wind) only play in the Garden.
- Test tool: `--mono` renders without directional audio.

## Static removed (new in v0.0.36)

Every hiss-like part of the continuous sound is gone: room-tone hiss and mid-band noise, white noise in the fridge and lamp buzz, the fan's bright air, the leaf rustle in the wind, the portal shimmer, and the dense torch crackle (torch pops are now few and soft). Crickets are quieter and lower. A gentle low-pass sits over the final mix as well. What is left is low hum and rumble, soft wind and the occasional drip. In test renders almost no energy remains above 4 kHz.

Directional audio is now **off by default**. (Its setting was renamed internally, so it starts off for everyone once; turn it on in Settings > Sound if you want it.)

## No PC fan (new in v0.0.37)

The PC fan sound has been removed completely. The computer is silent now; the fridge, lamps and drips are unchanged.

## No steady noise anywhere (new in v0.0.38)

Measured with a spectrum analysis of every sound layer: the continuous noise beds were the steady, never-changing hiss. They are gone: the room tone is now only low hum tones (no noise rumble), the fridge has no noise, the torch roar is removed (torches only give the occasional soft pop), and the wind is no longer a constant bed - it now swells now and then and is completely silent in between (about half of the time). The remaining continuous sounds are tonal hums (room, fridge, lamps, portals) and the crickets.

## The Colosseum (new in v0.0.39)

The second test environment. Pick **The Colosseum** at the apartment computer,
then walk through the front door as usual.

* **Scale.** The great wall is 200 x 162 tiles across and 42 high (the Roman
  one was about 189 x 156 and 48 m); the arena floor is 96 x 58 (the Roman one
  85 x 50). The whole apartment would fit in one corner of the arena.
* **Marble and gold.** Everything is polished marble with gold inlay: three
  levels of arches between gold cornices and a window attic, 36 rows of seats
  with a broad flat promenade (the diazoma) halfway up, four gates (east, south,
  west, north) with arched tunnels through the wall, and a gold-ringed arena
  floor. Red banners with gold borders, suns and fringes hang from the cornices
  and ripple although there is no wind.
* **Adrift in the void.** No sky: the land the arena stands on ends in torn
  crags, old trees and bushes hang on around the edge, and rock and earth
  fragments drift in the dark above and below it. Step off the edge and you fall;
  after a long drop you are put back at the start.
* **Fire.** About 110 braziers of marble and gold burn on the rim of the wall,
  the plaza, the ambulatory, the promenade and the arena.
* **You arrive flying,** 75 tiles above the arena and looking down. Flight is
  the same speed as everywhere else and goes up to 140 tiles high, so there is
  room to fly during combat later. Space rises, Left Ctrl descends, W flies
  where you look.
  Land anywhere: on the arena floor, the seats (each row is a step you can walk
  up), the promenade, or the top of the great wall.
* **Way home:** the red plane in the grass east of the plaza, straight out from
  the east gate, between two braziers.
* Saves made in the Colosseum bring you back there, in the air if you were.

## The crowd and the petals (new in v0.0.40)

Two additions to The Colosseum.

* **A crowd that is not there.** Far off, echoing and drowned out, the void
  replays the roar of the arena at its height: a constant faint murmur of
  voices, and every five to twelve seconds the crowd erupts in a swell of
  cheers, whoops and claps, or a long low jeer, then fades back. They come
  from all around. It is loudest inside the bowl and thinner and further away
  outside the great wall. It is made of voices (no steady hiss) and obeys the
  Sound switch and the ambience volume.
* **Rose petals** (reds and pinks) fall from the top of the sky as if thrown by
  that crowd, drifting inward and down towards the middle of the arena,
  fluttering and flashing as they tumble. More fall around you wherever you
  are in the bowl.

## Faster, and real arches (new in v0.0.41)

* **True arches.** Every arch of the great wall is now a real opening through
  it: 68 ground-floor arches you can walk through from the plaza into the
  ambulatory, two upper storeys of arches you can see through and land in (on
  their sills), and open attic windows. The wall is 2 tiles thick, so you see
  through the arches to the seats and the void beyond. The gold frames are
  painted on the stone round the openings. The backs of the seats are plain
  fluted marble between gold pilasters.
* **The way home** now stands in the grass east of the plaza.
* **Flight** is back to its normal speed (it still goes 140 tiles high here).
* **Speed, with nothing changed on screen:**
  * Rays skip whole 8 x 8 blocks of tiles when nothing in the block reaches
    the ray's height (the empty air over the arena, the plaza and the void).
  * Each light is only tested by the cells that can see the sphere it
    reaches; flames outside the view are skipped.
  * A ray only tests a scenery piece in a tile when the two overlap in height.
  * The prebuilt programs use instructions every x86-64 CPU since about 2010
    has (SSE4.2); `.cargo/config.toml` does the same for builds from source.
  At 480 x 264 cells a Colosseum frame now does about a third of the work it
  did.

## Real trees in The Garden (new in v0.0.42)

The Garden's round, blobby trees are now tall conifers (7.4 to 10 tiles high,
taller than the garden walls): a tapering red-brown trunk, bare low down, then
seven to nine whorls of drooping branches narrowing to a spire. The whorls
are slightly off-centre and out of round, their hems are ragged with hanging
branch tips, there are gaps between the branches, and the undersides stay in
deep shade. Every tree is a little different. The fallen apples are where they
always were, so saves still match.

## Conifers round The Colosseum (new in v0.0.43)

The old giants clinging to the Colosseum's island, and the lone trees on the
drifting fragments of earth, are now the same kind of conifer as The Garden's,
built bigger: about 6 to 17 tiles tall, each one a little different.

## True first person (new in v0.0.44)

You have a body. Look down and you see it: a bright neon-red silhouette, like
the portals but calmer (a faint slow shimmer, edges burning brightest so the
limbs stand out). It glows but gives off no light.

* Looking straight down you see your chest at the bottom of the view, your arms
  hanging at your sides with the hands a little forward, and the tips of your
  feet ahead.
* Arms and legs swing as you walk. Crouching bends the knees and leans the back
  forward. Lying prone you are propped on your elbows with your forearms on the
  ground in front of you.
* There is no head: the camera is your head.
* Display menu: **Show your body** turns it off and on (saved with your
  settings).

## A plainer body (new in v0.0.45)

* The body is androgynous: the torso is one plain, flat-fronted shape from
  shoulders to hips, slimmer than before, with no chest curves.
* Walking no longer drives the knees down towards the floor: standing legs are
  nearly straight, the swinging foot lifts off the ground, and no part of the
  body ever dips below the floor.

## Smooth torso, real hands (new in v0.0.46)

* The torso is a single smooth piece with an oval cross-section (wide and
  shallow), no longer a stack of rounded bars.
* Each hand has a palm and five fingers: four of three bones each and a thumb
  of three, every joint bending. Hands hang palm-in with the thumb forward and
  the fingers loosely curled; lying prone they rest palm-down with the thumbs
  in. Crouched low, the arms come forward so the fingertips stay off the
  ground.
* For animation: each hand has a pose (`HandPose`: a curl for each finger from
  straight to a tight fist, and a spread), with relaxed, open and fist poses
  ready to use.

## Crouching legs (new in v0.0.47)

Fully crouched, the legs no longer vanish behind you: the hips sink to about
knee height, the feet stay forward under the chest, and the knees come up and
splay out either side of the body, so looking down you see your knees, shins
and feet.

## Steady arms (new in v0.0.48)

Walking while crouched no longer makes the arms shake. The arms used to be
pushed forward in small steps until the fingertips cleared the ground, so they
jumped back and forth every frame; now they come forward smoothly, just as far
as needed, and swing less while crouched. The hand's thumb side is also worked
out in a way that can never flip.

## Natural hips, relaxed hands (new in v0.0.49)

* The hips no longer jut out: the hip joints sit inside the torso and the
  thighs are slimmer, so the legs never stick out past the sides of the body.
* Hands rest more naturally: fingers closer together and evenly, gently
  curled, the thumb lying alongside the index finger.
* The silhouette's edge glow is softer, so where pieces overlap (the thighs
  under the torso, the arms against the body) no inner outlines show: it reads
  as one shape.

## A little hip, and arms round the knees (new in v0.0.50)

* A pelvis: a short, slightly wider oval at the base of the flat torso, so the
  body has a little shape at the hips without losing its plain front. The
  thighs come out of it and never bulge past it.
* Crouching, the arms reach forward and a little out over the knees, just far
  enough that the knees never pass through them, moving smoothly as the knees
  do. Walking crouched takes shorter steps with the feet barely lifting, like a
  real crouch-walk.

## Steady chest while walking (new in v0.0.51)

Looking straight down while walking, the chest no longer bobs away from you
(showing its top end). The camera bobs as you walk, but the body used to stay
fixed to the feet, so the two moved apart. Now the upper body rides the bob with
the eyes (the camera is the head) and the legs take up the difference at the
knees. The swinging foot also leaves and meets the ground more gently, and a
crouched arm reaching round the knees moves without small jolts.

## Flying poses (new in v0.0.52)

* **Floating in place:** the body hangs upright with the right knee raised a
  little and the left leg perfectly straight, both feet pointed down, arms
  loose at the sides; the legs drift very slightly.
* **Flying forward:** the whole body swings out behind your head, pivoting at
  the eyes, until it trails out nearly level behind you with the legs straight
  and the arms laid back along the body. Slowing down brings it back upright.
* The poses ease in on take-off and out on landing.

## The graphics card helps draw (new in v0.0.53)

Until now every frame was drawn entirely by the processor (CPU). Now the
graphics card (GPU) does the most expensive part: for every cell it traces the
ray into the world (walls, arches, doors, flames, scenery, your body) and adds
up the light from every torch and brazier, shadows included. The processor
then paints the result as before, so the picture is the same; in testing, the
two agree on what every cell sees.

* **Display menu: Use graphics card** (on by default). Off draws everything on
  the processor as before. It shows "None found" if there is no usable card.
* If no graphics card is found, or it fails, the game carries on drawing on the
  processor by itself.
* The frame stats line (top right) shows `gpu N.Nms` while the card is drawing, or `cpu`.
* With the card on, torch shadows are always the full-quality kind (the
  "fast shadows" shortcut only applies to processor drawing).
* It uses Vulkan where available (Windows and Linux), then DirectX 12 on
  Windows, then OpenGL. On Linux it needs the usual Vulkan or OpenGL drivers,
  which every desktop has.
* The painting moved onto the card in v0.0.56 (below). Next stage: the glyph
  drawing.

## 3px cells (new in v0.0.54)

The cell size now goes down to 3px (Display menu, or the cells-smaller key).
At 3px the glyphs are too small to read as letters, so the picture looks like
finely textured pixels. (Since v0.0.57 auto detail can pick it when the
graphics card paints the picture; see below.)

## 2px cells, to try (new in v0.0.55)

The cell size now goes down to 2px. At 2px each cell is a tiny patch of colour,
so the game looks like a smooth pixel renderer rather than ASCII. Like 3px it is
a manual choice when the processor draws (auto detail stops at 4px there). Since
v0.0.56 the graphics card paints the cells, which was the processor's biggest
job at this size.


## The graphics card paints too (new in v0.0.56)

The graphics card now also paints every cell: textures, colour, fog,
moonlight, torch light, fireflies and the lantern. The processor only draws
the glyphs. The picture is the same as before: an automatic test checks the
painted cells against the processor's own, and screenshots match.

* The frame stats line says `gpu+paint` when the card is painting.
* This is mainly for 2px and 3px cells, where the painting was the
  processor's biggest job.
* If a card will not take the painting shader, the game uses the card for
  tracing only, as in v0.0.55. If the card fails, it draws on the processor.
  Turning off "Use graphics card" in the Display menu also draws on the
  processor.

## Auto detail goes down to 2px on a graphics card (new in v0.0.57)

When the graphics card is painting the picture (the stats line says
`gpu+paint`), auto detail can now step down to 3px and then 2px. It uses the
same rules as for every other size: it only tries a finer size after a few
seconds of clear spare time, and only if that size is predicted to still fit
comfortably in a 60 fps frame. If frames run slow it steps back to a coarser
size and does not try the finer one again.

* On the processor (no graphics card, or "Use graphics card" turned off) auto
  detail still stops at 4px. If the card stops painting while the game is at
  2px or 3px, it goes straight back to 4px.
* "Auto detail favours speed" keeps a bigger safety margin, so it may settle
  at 3px or 4px instead of 2px.
* Choosing a cell size by hand still turns auto detail off.

## The Apartment: furniture you can stand on, real clothes, a taller ceiling (new in v0.0.58)

* **Furniture is solid all the way up.** Jumping onto the sofa, bed, coffee
  table, toilet or into the bath no longer traps you inside it: you land on
  top and can walk around up there, then step or jump off. This works for
  every solid piece of scenery in every place. A jump that only just reaches
  a top pulls you up onto it, and if you ever do end up inside something, you
  can always walk out. The TV, the monitor, the bedside lamp and the wall
  cupboards are solid now too, so you cannot stand inside them.
* **Clothes.** The squashed spheres on the floor were meant to be wadded-up
  clothes. They are gone. Every piece of clothing is now a garment lying flat:
  T-shirts (some with a print), hoodies with a hood, pocket and drawstrings,
  jeans with a waistband, button, fly and turned-up cuffs (one leg sometimes
  folded back), rumpled heaps with folds and a trailing sleeve, and towels in
  the bathroom. Seams, collars and creases catch the shade.
* **Ceiling.** Measured against your body the old ceiling was about 10.6 ft,
  but the furniture is built at about 1.5 to 2 times life size, so against the
  furniture it looked like 5 to 6 ft. The ceiling is now 1.6 times higher, so
  it reads as about 10 ft against the furniture. Doorways keep their height,
  with wall above them. The hanging bulb, the tube lights, the curtains and
  the shower rail go up with the ceiling, and the tube lights are a little
  stronger so the rooms stay as bright as before.

## Apartment polish (new in v0.0.59)

* **Monitor:** the neck now rises behind the screen instead of into it, and
  the screen is a taller 16:9 on a taller stand.
* **TV:** an old boxy CRT on its stand: a deep cabinet with the tube's hump
  behind, a bezel around a dark curved screen, knobs, a red standby light and
  rabbit ears.
* **Fridge:** taller, a fridge-freezer with the seam between the doors and two
  long handles.
* **Odd black triangles and lines** (on the kitchen bin, on the side of the
  fridge) were shadows: a round object shading its own far side, and very thin
  strips (door seams, oven windows) throwing hairline shadows. Neither happens
  any more. Bedding no longer throws long shadows across the bed either.
* **T-shirts and hoodies:** sloping shoulders, a neck opening with the dark
  inside showing and a ribbed collar, shaped sleeves (sometimes one folded
  back over the chest), a bunched hem, creases that stay on the garment, and
  prints (a block, stripes or a round logo). Hoodies have a hood with its dark
  opening and rolled rim, a ribbed waistband, elbow creases and cuffs,
  drawstrings, and a pocket or a zip.
* **The bed:** the squashed spheres are gone. A thick soft-edged duvet is
  kicked down to the foot and folded back on itself in a fat wavy roll,
  rucked with creases, hanging over the side and the foot. The bottom sheet is
  askew with a corner pulled off the mattress, and a sheet is dragged down the
  side of the bed onto the floor. Stains on sheets and towels are smaller and
  fainter.

## A bigger player (new in v0.0.60)

The player is now 1.5 times the size (`player::SCALE` in `src/player.rs`;
1.0 is the old size). The body model, its proportions, its hands and every
pose and animation (walking, crouching, lying prone, floating and flying)
scale together, as do the eye heights for standing, crouching and prone, the
width you collide with, the head clearance, the jump (half as high again,
with the same time in the air) and the ledge you can climb onto from a jump.
Walking, running, dashing and flying speeds are unchanged.

* **Doors** stay 1.0 tall: that is about 1.23 times the new body height (a
  7 ft door for a 5 ft 9 in person), and in proportion to the Apartment's
  furniture. Standing, you clear every doorway; a test walks the new body
  through every door in the Apartment and the Garden. A running jump through
  a doorway now bumps the lintel, as it would in life.
* Indoors you cannot climb onto anything that would put your head through
  the ceiling.
* The gap between the desk chair and the foot of the bed is tighter with the
  wider body, but still passable.

## Apartment fixes (new in v0.0.61)

* **The computer's menu** widens to fit its longest line, and descriptions
  wrap onto more lines when the window is too narrow, so no text runs out of
  the panel at any window size (a test checks five sizes).
* **Kitchen wall cupboards** hang higher up the wall, leaving a clear band of
  tiles above the worktop.
* **The TV screen** is dark glass with rounded corners. The oval that
  showed through it is gone.

## Flowers, bushes, rocks, the sky and taller doors (new in v0.0.62)

* **Doors** are about 1.5 ft taller (1.21 instead of 1.0), in the Apartment
  and the Garden, with the stone or wall above them rising to match. The
  handle stays at hand height and the door's panels follow it. The Apartment's
  front-door portal is as tall as the doorway.
* **Flowers** are real flowers now, each kind following its colour: poppies
  (red), buttercups (yellow), daisies (white), asters (violet), cosmos (pink),
  tulips (orange) and cornflowers (blue). Each has a curved stem with one or
  two leaves, a head of shaped petals (a new flower-head shape: petals on a
  shallow or deep cup, deeper-coloured at the base and paler at the rim) tilted
  to one side, sometimes a second inner ring of petals, and a golden, dark or
  green centre. They are a little bigger than before. Picking one takes all of
  its pieces.
* **Bushes** are mounds of overlapping leafy clumps with a ragged, see-through
  fringe round their outline, sprigs of leaves poking out, twigs at the foot,
  and on some of them red berries or white blossom.
* **Rocks** are faceted boulders (a new shape: a jittered twelve-sided stone
  with a flat base), half sunk in the grass, often with smaller stones beside
  them, mottled, with moss and lichen on the faces turned to the sky. The
  Colosseum's rocks and the chunks of rock drifting in the void use them too.
* **The far hills and mountains** go all the way round without a seam: a low
  dark ridge of wooded hills in front of hazy mountains with sharp peaks, the
  highest capped with snow. They are still drawn only where the sky meets the
  horizon, so they cost almost nothing.
* **No star** shows in front of the moon any more.
* The cups on the living-room table sit on the table.

## Fixes (new in v0.0.63)

* **Round posts and stones have tops.** Upright cylinders were open tubes,
  so from above you could see into them (the lantern's stone pedestal in the
  Garden had no top). They now have a flat top face.
* **The living-room table:** the bottle no longer hangs off the edge, and
  nothing sits inside the pizza boxes. A carton and a cup rest on top of the
  boxes; a carton, a cup and the bottle stand in the free strip at the end.
  A test checks that everything on the table rests on it.

## The Garden's doorways stand empty (new in v0.0.64)

The Garden no longer has doors: every doorway keeps its frame and the stone
above it, but nothing hangs in it, so you walk straight through. There is
nothing to open there any more. The Apartment keeps all of its doors. Saves
from earlier versions still load (the Garden's old door states are ignored).

## Fix (new in v0.0.65)

Standing in a doorway and looking up, the underside of the stone (or, in
the Apartment, the wall) above the doorway was missing and the sky showed
through. It is drawn now.

## Drop out of flight (new in v0.0.66)

While flying, double-tap Space (two presses within 0.3 s) to stop flying and
fall. Landing never hurts. A single press still rises as before, and the
press that takes off does not count as the first half of a double tap. The
on-screen controls list it on the "Fly" line.

## Dashing in flight (new in v0.0.67)

While flying, a dash follows the angle you are looking: look up and it
climbs, look down and it dives (but never through the ground, a ceiling or
anything solid, nor out of the top of the sky). Forward and back follow the
look angle; left and right stay level. A tap of the dash key with no
direction held dashes straight where you are looking. On foot dashes stay
level as before.

## Speeds (new in v0.0.68)

Fastest to slowest: a dash in flight (19 tiles/s for 0.24 s, about 4.6
tiles), sprinting in flight (8.5), flying (6.5), a dash on foot (15 tiles/s
for 0.215 s, now about 3.2 tiles instead of 2.5), running (5.4, unchanged),
walking (3.0, unchanged). Dashes are short bursts; the others are cruising
speeds. Climbing and diving in flight can reach the flight sprint speed.

## Longer dashes (new in v0.0.69)

Dashes go further at the same speeds: about 4 tiles on foot (0.267 s at 15
tiles/s, was 3.2) and about 5.7 tiles in flight (0.30 s at 19 tiles/s, was
4.6). The speed ranking is unchanged, the moment of invincibility still
covers the whole dash, and the cooldown still stops dashes chaining.

## Plain arch undersides (new in v0.0.70)

The undersides of The Colosseum's arches had a gold grid laid along the
world's axes, so it cut across each curved arch at its own odd angle. They
are now plain marble, the same on the processor and the graphics card.

## Updates list (new in v0.0.71)

The main menu has an **F** key in the bottom right with a speech bubble:
"Press F to see updates". Press `F` (or click the key or the bubble) to open
a list of every version, newest first, with one short line per change. Rest
the pointer on a line, or step through them with Up/Down, and a box shows
the details (the numbers behind the change). The wheel, Page Up/Down and
Home/End scroll; `F`, `Esc` or the Back button return to the main menu.

The list lives in `src/changelog.rs`. A test fails if the current version is
not at the top of it, so every new version gets its entry.

## A silent main menu (new in v0.0.72)

The main menu (and the Updates list) no longer plays the Apartment's low
room tone, creaks and knocks. Sound starts when you start or load a game.
The pause menu inside a game still keeps the place's sounds, quieter.

## The Colosseum's market, training dummies and the ornate apple (new in v0.0.73)

The Colosseum is the place to test combat, and now has what that needs.

**The market.** Four striped stalls stand in the ambulatory just inside the
east gate (the side with the portal home), two on each side of the passage,
well away from the arena. Each has an emblem on a pole above its awning:

| Stall | Canvas | Emblem | What it holds |
|---|---|---|---|
| Magic | violet | glowing orb | spells (none yet) |
| Weapons | red | crossed swords | weapons of every tier (none yet) |
| Armor | blue | crested helmet | armor by slot: Head, Body, Pants, Gloves, Boots, Back (none yet) |
| Training dummies | green | dummy's head | the dummy controls |

Press `E` at a counter to open its screen; `Esc` or `E` closes it. The
world waits while a stall's screen is open. The shops show empty shelves,
ready for their stock.

**Training dummies.** The dummy stall sets:

- Health: 1, 10, 50, 100, 500, 1,000, 10,000 or infinite.
- Damage per hit: none, 1, 5, 10, 20, 50 or 100.
- Movement: stand still, turn to face you, wander, patrol, chase you, or
  circle you. Moving dummies hop along, a little slower than you walk.
- How many to add at a time (1 to 6), and buttons to add them, restore
  their health and remove them all. Up to 12 can be in the arena.

Changing health, damage or movement changes the dummies already in the
arena at once. They appear round the middle of the arena, with a health bar
over each. Dummies that deal damage have glowing red eyes and strike by
touch, at most once a second; a dodge's invincibility slips past. If your
health reaches 0 you are knocked out and wake where you arrived, at full
health. Nothing can hurt the dummies yet (weapons and magic come next), and
they are not kept in saves.

**The ornate apple.** A ruby apple laced with gold floats, bobbing and
slowly turning, over the middle of the arena. Press `E` to take it: it goes
on your hotbar, each bite heals 20 like a garden apple, and it is never used
up (its slot shows INF). It is kept in saves.

## Help and map folded away (new in v0.0.74)

The controls panel and the minimap no longer take up the screen when a game
starts or loads. A label in each corner says how to open them: "Press H for
help" at the bottom left and "Press M for map" at the top left (with your
own keys if you have rebound them). The same keys fold them away again.

## The entrance (new in v0.0.75)

Starting or loading a game from the main menu opens on a picture of huge
32px cells that steps down through every cell size, about half a second
each, to the finest: 2px while the graphics card paints, 4px on the
processor alone (or to the size chosen in Settings, if one is pinned). In
the middle of the screen, "Press = to increase graphics / Press - to
decrease graphics" (your own keys if rebound) shows the size as it goes,
stays a moment once the sweep is done, then fades. Pressing either key
during the sweep ends it and takes over. Automatic detail carries on from
there as usual.

## Bandwidth and Bits (new in v0.0.76)

Health is now **Bandwidth**, your system integrity in the net. The bar, the
apples and the messages all use the new name, and reaching 0 is a crash.
**Bits**, the currency of the net, are shown at the top right of the
inventory. You start with 0 (nothing pays or costs Bits yet), and they are
kept in saves. Older saves load with 0 Bits.

## Skills and XP (new in v0.0.77)

The 18 skills from the design bible are in. Levels run from 1 to 99 on 75%
of Old School RuneScape's XP curve, so level 99 takes 9,775,823 XP.
Bandwidth starts at 10 and every other skill at 1. Skills are kept in
saves; older saves load as a new player's skills.

- **Skills tab** (the inventory's middle tab; Q and E switch tabs): a grid
  of every skill with its level, coloured by group (combat, gathering,
  artisan, support). Point at a skill or pick it with the arrows to see its
  XP, the XP to the next level with a progress bar, its OSRS counterpart,
  and the next thing it unlocks. Your total level is at the bottom.
- **XP drops:** XP earned floats up the right side of the screen.
- **Level-ups:** a banner, a sound and a message, naming anything the new
  level unlocks.
- **Testing:** nothing earns XP yet (hitting dummies will, from B1). Until
  then the dummy stall has "Test" rows: pick a skill and an amount, then
  grant it.

## Skill trackers (new in v0.0.78)

As in RuneLite, a skill can be kept on screen while you chase its next
unlock. Open the Skills tab, then drag a skill out of the panel and drop it
anywhere on the screen. Its tracker shows the skill's level, a progress bar,
the XP to the next level and its next unlock (or how far through the level
you are). Up to 6 trackers can be up at once, and they are kept in saves.
While the Skills tab is open, trackers are outlined: drag one to move it,
or click the x in its corner to close it. Dropping a skill that already has
a tracker just moves that tracker.

## Gear and level requirements (new in v0.0.79)

Every piece of gear now has a tier, a slot and level requirements, from one
table in `src/equipment.rs` (new gear is only ever added at the end of it,
so saved gear keeps its identity). Two tiers are in:

- **Weapons, Copper (lvl 1) and Silicon (lvl 10):** Data-Blade and
  Pulse-Gauntlets (Intrusion), Mainframe Maul (Overclock), Packet Blaster
  and Vector Rifle (Ping), Syntax Wand (Scripting), Compiler Staff
  (Scripting and Encryption).
- **Armor, Copper and Silicon:** Chassis (Heavy Plating), Mesh (Proxy
  Shroud) and Vestments (Logic Robes), each as a head, body and legs piece.
  Armor needs Firewall plus its style's skill (Overclock, Ping or Scripting).

Stats come with the combat triangle (roadmap C1). The Weapons stall stocks
weapons by tier (Tab or click the tabs), the Armor stall stocks armor by
slot, and any piece can be taken free while testing. Requirements show in
green when met and red when not, at the stall and in the inventory (items
and equipment tabs). Putting on something you aren't levelled for is refused
with the reason. Train the skill (for now with the dummy stall's test XP)
and it goes on.

## Hitting dummies (new in v0.0.80)

Combat's first loop, before real weapons arrive: in The Colosseum,
**left-click** jabs the training dummy under your crosshair if it is within
3 tiles (a stand-in attack: 1 to 6 damage, once every 0.6 seconds).

- Each hit shows a red damage number rising off the dummy, and its health
  bar drops.
- At 0 health the dummy shatters into tumbling bits and rebuilds where it
  first stood after the time set at the dummy stall's new "Rebuild after
  breaking" row (3, 5 or 10 seconds, or never). "Restore their health"
  rebuilds broken ones at once. Infinite-health dummies never break.
- Hits train **Intrusion** (4 XP per point of damage) and **Bandwidth**
  (1.33 XP per point), the same rates as OSRS.
- **XP per hour:** every skill tracker now shows XP/h, worked out over the
  last 5 minutes of play (never over less than 30 seconds, so the first hit
  doesn't read as millions an hour). XP granted with the test controls
  doesn't count. This is the readout for tuning how long levels take.
- XP pop-ups now appear just right of the crosshair, clear of trackers.

## Lock-on targeting (new in v0.0.81)

The rhythm-shooter core of combat ("Lock, Sweep, Execute"), on the dummies:

- **Hold left mouse** and a dotted reticle rings the crosshair. Sweep it
  across dummies: each one that rests inside it for a moment locks on,
  with a numbered bracket and a chime that climbs a scale with every lock.
  "LOCKS 3/8" under the reticle counts them against your cap.
- **Release** to fire a rhythmic burst, one shot per lock in the order you
  locked them. For now each shot is a stand-in instant beam (the Packet
  Blaster's real bolts come next).
- **Damage falls off per lock:** the first lock hits for a full roll (1 to
  6), each next one for 88% of the one before. More locks always deal more
  in total (8 locks about 5.3 times one hit), but each target gets less.
- **Cap:** 4 locks at Ping 1 rising to 16 at Ping 99. Wielding a Packet
  Blaster adds 4 (8 at Ping 1, 20 at 99); a Vector Rifle locks just 1.
  Locking also gets quicker as Ping rises.
- Locks drop if their dummy breaks or leaves sight; opening a menu
  mid-sweep fires nothing. A quick tap with nothing locked still jabs.
- Shots train **Ping** (4 XP per damage) and Bandwidth (1.33 XP per damage).

## Locks hold off screen (new in v0.0.82)

A locked target stays locked when it swings off screen or behind cover, as
long as it stays within 30 tiles. Its bracket shows again when it comes back
into view, and its shot still lands. A lock drops only when its dummy breaks
or gets more than 30 tiles away.

## The Packet Blaster (new in v0.0.83)

Take the Copper Packet Blaster from the Weapons stall and equip it. Your right
arm raises it into view: a chunky copper pistol with a glowing cyan emitter,
aimed where you look.

- **Hold** left mouse to lock targets, **release** to fire a burst. Each beam
  leaves from the emitter's tip.
- **Tap** with nothing locked for a snap shot straight ahead (it replaces the
  jab while the Blaster is held).
- **Pacing, no heat:** after a release the Blaster recharges for the length of
  the burst plus 0.18s plus 0.03s per lock. That is about 0.3s after a single
  shot and about 1s after an 8-lock burst. While it recharges, a bar under the
  crosshair empties and the emitter goes dark. If you release early, the shot
  waits and fires as soon as it is ready.
- Each shot kicks the gun back a little.
- Shots train **Ping** (4 XP per damage) and Bandwidth (1.33 XP per damage).
- Overheat never applies to you. Later on it will be a bar on enemies that your
  attacks fill.

## The beat (new in v0.0.84)

The Colosseum has a background groove: darksynth at 110 BPM in A minor
(Am, F, Dm, E), played live by the game.

- **Calm:** just a low, dark pad.
- **Fighting** warms it up. Each lock, hit, break or hit taken adds heat.
  - As the heat rises, the kick comes in, then the rolling bass, then the clap
    and hats, then an arpeggio.
  - Each layer starts on the next bar, so it always lands in time.
  - About 5 seconds after the last action, things cool and the layers fade
    back out.
- **Shots are never delayed for the beat.** They fire the instant you release.
  The lock and shot pings climb C D E G A, which fits the song's key.
- **Settings > Sound > Music volume** sets how loud it is. Set it to 0 to turn
  the groove off.

## The Data-Blade (new in v0.0.85)

Take the Copper Data-Blade from the Weapons stall and equip it. Your right
hand raises a copper hilt with a bright cyan light-blade, and each swing
leaves a streak of light.

- **Tap** left mouse to **slash**: it cuts the nearest dummy in front of you
  within about 3 tiles. You can slash again after a short moment.
- **Hold** to lock targets, then **release** to **dash-strike**: you zip to
  each lock in turn, turning to face it, cut it, and end up beside the last
  one. Later locks hit for less, as with the Blaster.
  - If you're flying, the dash brings you down to the targets.
  - A wall in the way ends the chain.
- **Attack style (X):** cycles Balanced, Precise and Heavy, as in OSRS.
  - Precise trains Intrusion.
  - Heavy trains Overclock.
  - Balanced splits the XP between the two.
  - The current style shows at the bottom right while the blade is held, and
    it is saved with your game.
- With the blade, the number of locks and the lock speed go by **Intrusion**
  instead of Ping.
- Every hit also gives Bandwidth XP (1.33 per damage).

## Groove v2, and your pace sets the tempo (new in v0.0.86)

The Colosseum's music is now "Livewire groove v2", replacing the first
groove. It's dirty, heavy darksynth in A minor with a B flat for bite:

- a distorted, galloping bass that jumps octaves;
- a hard, clipped kick;
- a big gated snare;
- driving hats and crashes;
- a supersaw riff.

**Fighting brings the layers in.** Locks, hits and breaks add heat, and each
layer slams in on the next bar as the heat rises. About 5 seconds after the
fight ends they fade back out.

**Your pace sets the tempo.** The game tracks how hard and fast you play: how
often you attack (every swing and shot counts, hit or miss, and hits count
extra) and how fast you move (running, dashing, flying). Both are smoothed
over about 3 seconds.

- Flat out, the music speeds up to 150 BPM.
- When you relax, it slows to 96 BPM.
- It glides at up to 8 BPM a second, so it never jumps.
- Shots are never delayed to match it.

Music volume is under **Settings > Sound**.

## Dash-strike exit dodge (new in v0.0.87)

Nothing can hurt you while a Data-Blade dash-strike chain is running. When the
last cut lands (or a wall cuts the chain short), you dodge out about 4 tiles
in whichever direction you are steering with the movement keys, or straight
back if you aren't steering. You stay invincible until the dodge is done.
This free dodge doesn't use up your own dash.

## Each style's lock-on trait (new in v0.0.88)

- **Melee stacks locks.** With a Data-Blade, keep the reticle resting on a
  target and it locks again each time the lock timer fills. Its bracket shows
  x2, x3 and so on. Each lock is another cut in the dash-strike combo: you
  stay on that target and cut it again before moving to the next.
- **Ranged locks a quarter more.** The Packet Blaster gets +25% locks: 5 at
  Ping 1, up to 20 at Ping 99. It never stacks on one target.
- **Magic** will be the modular style and the only one that builds up enemy
  overheat. That comes with the Syntax Wand and the spell compiler.
- Falloff is unchanged. Each lock in a release does 88% of the one before, so
  extra locks add less and less. Every extra lock also costs time to lock and
  time to deliver.

## Fixes and flying dummies (new in v0.0.89)

- **Melee locks are slower and more deliberate.** With a Data-Blade, the
  reticle must rest on a target for 0.35 s to lock it, or to stack another
  lock on it. That time drops to 0.18 s at Intrusion 99. Blaster locks stay
  quick: 0.12 s, down to 0.03 s.
- **Entering an area doesn't change the detail.** When you arrive somewhere,
  automatic detail waits 5 seconds before judging the frames, so the slow
  first frames while the area loads no longer bump you from 2px to 3px. If it
  still drops a while later, that area really is heavier on your machine. You
  can pick a fixed size in Settings, or turn auto detail off, if you'd rather
  it never changes.
- **Dummies can fly.** The dummy stall has a new **Flight** setting:
  - **On the ground:** as before.
  - **Hovering:** they float about 2.5 tiles up, bobbing gently.
  - **Flying:** when chasing, circling or facing you, they meet you at your
    height. Otherwise they roam between about 1.5 and 5 tiles up.

  Locks, Blaster shots, slashes and the dash-strike all reach them in the
  air. The dash climbs to a flying target and takes you into flight.
  Broken dummies fall apart from where they were.
- **Patrol and wander are fixed.** Patrol walks back and forth between two
  posts 7 tiles apart, pausing to turn at each end. Before, it barely drifted.
  Wanderers move faster, roam further and rest less.

## The Syntax Wand and overheat (new in v0.0.90)

The **Magic stall** now sells wands and staffs, by tier (Tab switches between
them). Take the Copper Syntax Wand and equip it. Your right hand opens palm
up and holds a **floating focus**: a ball of thermal fire with sparks
circling it, which flares when you cast.

- **Hold** to lock targets, then **release** to send a **Thermal Bit** at
  each lock in a quick burst. You see the bits fly: they curve out to the side
  and home in on their targets. If a target breaks before its bit arrives,
  the bit flies on.
- **Tap** to send one bit straight ahead. It hits the first dummy in its path,
  or fizzles against a wall or the floor.
- Locks go by **Scripting**: 4 at level 1, up to 16 at 99. That's the same
  count as melee, without stacking, and locking is as quick as the Blaster.
- Hits train **Scripting** (4 XP per damage) and Bandwidth (1.33 per damage).
  Later locks hit for less, as with every weapon.
- Pacing is a little quicker than the Blaster's: the burst's length, plus
  0.14 s, plus 0.02 s per lock.

**Overheat (magic only).** Each Thermal Bit fills an orange bar under the
dummy's health bar, and later locks fill it less. Overfill the bar and the
dummy **burns out**: BURNOUT flares over it, it takes 30 damage at once, and
the bar empties. With no new heat, the bar starts cooling after 1.5 seconds.
The Blaster and the Blade never build overheat, and nothing ever overheats
you.

## Loadouts (new in v0.0.91)

Switching only your weapon does little if your armor is built for another
style, so you switch whole **loadouts** instead: a full set of worn gear,
including the weapon, armor, rings and so on.

- **The LOADOUTS tab** in the inventory (Q/E moves between tabs) has 8 rows.
  - **SAVE** records everything you are wearing now. The set is named after
    its weapon's style: Melee, Ranged, Magic or Unarmed. A second set of the
    same style becomes "Melee 2", and so on.
  - **LOAD** puts it on. **CLEAR** empties the row.
  - With the keyboard: Up/Down picks a row, Enter loads it, R saves, and
    Delete clears.
  - The set you are wearing right now shows in green.
- **F1 to F8** put on loadouts 1 to 8 from anywhere, even mid-fight. You can
  rebind them under Settings > Keybinds.
- **The Equipment tab** has a row of quick LOAD 1-8 buttons by the tabs.
- **Swapping** takes 0.15 s. Your hand drops and comes back up, nothing can
  fire in that time, and any lock sweep or dash-strike in progress is
  cancelled.
- If a piece isn't in your bag anymore, or you can't use it yet, it is skipped
  and named, and the rest of the set still goes on.
- Loadouts are saved with your game.

## Armor stats and the combat triangle (new in v0.0.92)

**Stats.** Every weapon has **Power** in its own style (Melee, Ranged or
Magic). Every armor piece has **Defence** against each of the three styles,
plus a little Power in the style it is built for. Rings have no stats yet.
The shops show each item's stats. The Equipment tab compares the picked item
with what you wear, and its WORN TOTAL line adds up your whole outfit: Power
and Defence per style, with what that Defence does to a hit.

**The triangle** (bible §5.3):

| Armor | Built for | Strong against | Weak to |
|---|---|---|---|
| Chassis (Heavy Plating) | Melee | Ranged | Magic |
| Mesh (Proxy Shroud) | Ranged | Magic | Melee |
| Vestments (Logic Robes) | Magic | Melee | Ranged |

Each Defence point takes 0.5% off a hit of that style, and below zero each
point adds 0.5%. A full Copper set has +62 Defence against the style it
beats (31% less damage), +21 against its own (10% less) and −58 against the
style it fears (29% more). The split between pieces is: helm 25%, body 45%,
legs 30%. Silicon sets are stronger: +80, +30 and −40.

**Hits never miss.** Each hit rolls from 1 up to your **max hit**, then armor
shrinks it.
- Max hit = (5 + half your level) × (1 + Power ÷ 64).
- The level comes from the style's damage skill: Overclock for melee, Ping
  for ranged, Scripting for magic.
- Lock falloff still applies after that.

**Testing it.** The dummy stall has two new rows:
- **Their hits count as** Melee, Ranged or Magic. Your armor against that
  style decides what you take.
- **Their armor:** None, or a full Copper set of Plating, Shroud or Robes.
  Your weapon's style against it decides what you deal.

Firewall XP for damage taken while armored comes with C2.

## Dummies that fight back by style (new in v0.0.93)

The dummy stall's **"Their hits count as"** row now changes how dummies
attack, not just what their hits count as:

- **Melee:** they strike when they're right beside you, as before.
- **Ranged:** a glowing red wind-up (0.4 s), then a **fast, thin red ray**
  (13 tiles a second), fired every 1.6 s.
- **Magic:** a violet wind-up, then a **slower, fat violet bolt** (8 tiles a
  second), fired every 2.4 s.

Shots never home. Each one flies straight at where you were when it was
fired, so you can sidestep it, outrun it, or dash through it (the dash's
invincibility). Shots stop at the floor and the arena wall. Ranged and magic
dummies need some damage per hit set before they fire.

**Shooters keep their range.** On Chase or Circle, ranged and magic dummies
hold about 9 tiles away and back off if you get within 6. Melee dummies still
come right up to you.

**Firewall (defence):**
- **Dodging trains it.** A shot that passes within a tile of you without
  hitting counts as sidestepped, and anything that meets your dash's
  invincibility counts as dodged. Either way you earn 4 XP per point of damage
  it would have done. Being hit trains nothing.
- **Defensive style:** X now cycles a Defensive style for every weapon. Your
  hits then train Firewall instead of the weapon's skill. Melee cycles
  Balanced, Precise, Heavy and Defensive; ranged and magic cycle Normal and
  Defensive. The current style shows at the bottom right whenever a weapon is
  held.
- **Your Firewall level** takes 0.25% off every hit per level, about 25% at
  99, on top of armor.

## Crashing and respawning (new in v0.0.94)

When your Bandwidth reaches 0 you **crash**. The world freezes, the picture
tears sideways into static with **CONNECTION LOST** over it, and then a short
reboot screen runs. You come back **in The Apartment** at full Bandwidth, and
The Colosseum's dummies are cleared away. Later, towns will have checkpoint
terminals to respawn at instead.

**What a crash costs** is set under Settings > **Crash penalty**:

- **Easy:** nothing.
- **Normal** (the default): you lose every Bit you're carrying. Banked Bits
  will be safe once there's a bank.
- **Hard:** everything you carry goes into a **crash cache** where you fell,
  except your 3 most valuable pieces of gear (worn or in the bag). That
  includes the rest of your gear, your Bits, apples and flowers.
  - The cache is a corrupted, slowly turning block with a light in it.
  - A timer at the top of the screen shows how long it has left: 15 minutes
    of play.
  - Walk up to it and press **E** to take everything back.
  - If the time runs out, or you crash again before recovering it, the old
    cache is gone.
  - The cache is saved with your game.

**Bandwidth XP from hits.** Taking damage now trains Bandwidth a little: half
an XP per point of damage, at most 60 XP a minute, so it can't be farmed by
standing still. Dealing damage still gives the usual 1.33 XP per point.

## Routing upgrades the dash (new in v0.0.95)

There is **no stamina meter**: running and dashing never run out. Walking
(3.0) and running (5.4) speeds are unchanged.

Instead, the **Routing** skill upgrades the dash you already have from
level 1:

- **Level 10, Packet Dash:** the dash comes back after 0.4 s instead of
  0.55 s. Below level 10 it is exactly as before.
- **Level 40, Wall-Run and Node-Vault:** these come with Routing's training
  (roadmap G1), along with the net's super highways once the world exists.

To try Packet Dash now, grant Routing XP at the dummy stall's Test rows.

## Energy cells (new in v0.0.96)

**Energy cells** are the game's food. They come in three sizes, and each
restores Bandwidth at once:

| Cell | Bandwidth |
|---|---|
| Small | +10 |
| Medium | +20 |
| Large | +35 |

- **Getting them:** while testing, take five at a time from the **Magic
  stall's new Supplies tab** (Tab moves through Copper, Silicon and
  Supplies).
- **Using them:** they stack in one inventory slot per size. Drag them onto
  the hotbar to use mid-fight with 1–0 or F.
- **Plugging one in takes a moment:** for 0.6 s afterwards you can't attack
  or use another cell, like OSRS's eat delay. A sweep in progress is dropped.
  At full Bandwidth, nothing is used up.
- **Crashes:** on Hard, cells go into your crash cache with everything else.
- More kinds will come from the Synthesizing skill (roadmap step F4).
- The ornate apple is still the free, endless test heal.

## Survival tuning tools (new in v0.0.97)

Real balancing waits for public testers. Until then, this step makes
balancing easy to measure and easy to change.

- **Fight stats.** While there are dummies in The Colosseum, a readout on the
  left shows:
  - damage you deal per second (over the last 10 s);
  - damage you take per second;
  - how many dummies you've broken, with the average and last time to break
    one;
  - energy cells used;
  - your current hit range.

  The dummy stall's **Fight stats** row shows or hides it. **Restore their
  health** starts the stats afresh.
- **Health presets.** Dummy health can now be **Swarm** (about 2 of your
  average hits), **Standard** (about 6) or **Tough** (about 20), as well as
  the fixed values. The presets follow your current weapon and level, so
  they stay meaningful as you grow.
- **One tuning file.** Every combat number now lives in `src/balance.rs`:
  max hits, falloff, pacing, Defence, the triangle, cell healing, the eat
  delay, enemy reach, shots and overheat, and XP from damage taken.
- **Energy cells** now heal a share of max Bandwidth (10%, 20% and 35%).
  That's the same 10, 20 and 35 today, and they will keep pace if max
  Bandwidth ever grows.

## Abilities (new in v0.0.98)

The ability system is in. Each ability's own effect is built in the next
steps, one wave at a time.

- **The ABILITIES tab** in the inventory lists every ability from the design
  bible, with the skill and level that unlock it and a description. Unlocked
  ones are bright; locked ones are dim.
- **The hotbar.** Drag an unlocked ability onto any hotbar slot. Press that
  slot's key to use it. Abilities share the hotbar with items and cells.
- **Cooldowns.** Each ability has its own cooldown, drawn as a dark clock
  sweep over its icon with the seconds left. After any ability, all of them
  wait a **0.6 s global cooldown** (a lighter sweep). When one is ready
  again its slot flashes and a soft note plays.
- **Mid-sweep.** Abilities that use locks fire at your current locks when
  used during a lock sweep, instead of releasing the normal burst.
- **Feel.** Abilities have their own hand gesture, and heavy hits freeze the
  action for a moment (hit-stop) and shake the screen.
- **Test Pulse** is always unlocked, just for trying all this out. Mid-sweep
  it strikes your locks; otherwise it hits dummies right around you.
- Abilities whose effects aren't built yet are marked **D2** and say so when
  used.

## The ability plan (new in v0.0.99)

Every combat skill (Intrusion, Overclock, Firewall, Ping, Scripting and
Bandwidth) now gets an ability at **every level ending in 0**, plus a
**capstone at 99**: 60 abilities in all. They're all in the game's lists
now; their effects are built in waves, a level at a time.

- **The Abilities tab shows only what you've unlocked.** Drag one onto the
  hotbar, or pick it and press a number key to put it on that slot.
- **Click a skill on the Skills tab** (or pick it and press Enter) to see
  everything it unlocks, level by level:
  - what you already have is bright;
  - what's still to come is dim;
  - the next unlock is marked NEXT.

  Point at a line to read it in full. Esc, Enter, the X or a click outside
  closes the list.
- **Bandwidth** mixes survival abilities for the hotbar with **passives**,
  which are always on and never go on the hotbar. Bandwidth starts at 10, so
  its first passive (Error Correction) is already yours.
- **Scripting** gets fixed abilities as well as its spell-compiler parts,
  which still unlock at 1, 10, 25, 45 and 70. Both appear in its list.
- **Renamed:** Zero-Day Thrust is now Breach Thrust, and Zero-Day Lunge is
  now Exploit Lunge, so "Zero-Day" only names the level-80 gear tier.
- Abilities that aren't built yet say so in their description and when
  used. Test Pulse is still there for trying the system.

## The level-10 abilities (new in v0.0.100)

Six abilities now work, one for each combat skill. Reach level 10 in the
skill, open the inventory's Abilities tab, drag the ability onto the
hotbar, and press its key. **Abilities are cast with your free left hand;
your weapon stays in your right.**

| Ability | Skill | How it works |
|---|---|---|
| **Breach Thrust** | Intrusion | Your fist forms a spike of light and you lunge 2 tiles, piercing everything in a line. It hits harder on an *exposed core*: a dummy winding up a shot, or more than half overheated. |
| **Voltage Cleave** | Overclock | **Hold** the key: your fist draws back across your body as lightning crackles (up to 1.5 s). **Let go**: a backhand sweep sends a half-ring of lightning out in front, knocking dummies back. More charge means more damage and reach. Its cooldown starts when you let go. |
| **Active Shielding** | Firewall | **Hold** the key: your palm comes up and a curved wall of blue hexes forms in front of you. It soaks hits from the front (30 Bandwidth's worth) until it breaks or you let go; hexes go missing as it wears down. You move at half speed behind it. Blocking trains Firewall. |
| **DDoS Barrage** | Ping | Your palm fires a cascade of cyan packets, one per lock (up to 8), each bursting with splash damage. |
| **Heat Spike** | Scripting | An open-palm thrust: red-hot lines reach every lock and pour in a big burst of overheat. Two in a row burn a dummy out. |
| **Error Correction** | Bandwidth (passive) | After 8 s without dealing or taking damage, you regain 1% of max Bandwidth a second. The bar shimmers green and +1s float up. Bandwidth starts at 10, so it's yours from the start. |

- **Locks:** used during a sweep, DDoS Barrage and Heat Spike fire at the
  sweep's locks. Used without one, they lock the nearest enemies in view by
  themselves. With nothing in view they don't fire and cost nothing.
- **Hits** from abilities roll up to your max hit for the ability's skill
  level times the ability's multiplier, through the target's armor, and
  train that skill (plus Bandwidth).
- **Numbers** (damage, reach, shield strength, cooldowns) are placeholders
  in `src/balance.rs`, tuned in the full balance pass.

## Tester feedback (new in v0.0.101)

- **Melee locks faster, but stacks more slowly.** The first lock on a target
  takes 0.25 s (was 0.35 s). Each extra stack on the same target takes
  0.5 s, so piling locks onto one target is a choice. Both get about half
  as long by Intrusion 99.
- **Active Shielding stays up at least 1 second,** even from a quick tap.
  Hold the key to keep it up longer (up to 6 s), until it breaks.

## Threat indicators (new in v0.0.102)

Combat is heading towards a mix of **an on-rails rhythm shooter and a roguelite bullet-hell shooter**: fast,
airborne, bullet-hell, in first person. So you need to know what's coming
at you from where you can't see.

- **INCOMING:** a dummy's shot that's on course to hit you (its path passes
  within about a tile of you, arriving within 2 s) and that you can't see
  shows a red **INCOMING** tag at the edge of the screen, on the side it's
  coming from. Straight behind you shows at the bottom.
  - It slides round the edge as you turn the camera.
  - Its arrow grows as the shot closes in, and it flashes white in the
    last half second.
  - Once the shot is in view, the tag goes: the shot speaks for itself.
- **BEHIND YOU:** a melee dummy about to strike you from out of view shows
  an orange **BEHIND YOU** tag the same way.
- **Warning tone:** each new threat from out of view sounds a sharp rising
  tone (A to E) from its side.
- Dodge it with a dash sideways, up or down.

## Bullet patterns and Mixed dummies (new in v0.0.103)

Shooting dummies now fight in **bullet-hell patterns**. Each dummy takes
its four patterns in turn, and every shot does the full damage setting.

| Style | Patterns |
|---|---|
| **Ranged** (green rays) | **Burst:** four rays in quick succession at you. **Fan:** seven rays spread in an arc; dodge through a gap. **Sweeping line:** nine rays swept across at your height; jump, fly over or drop under. **Leading shots:** three rays aimed where you're heading. |
| **Magic** (blue orbs) | **Expanding ring:** 14 orbs bursting out level in every direction. **Spiral:** two arms of orbs turning as they stream out. **Orb wall:** a slow wall of orbs, three rows high, with a gap to slip through. **Clusters:** fat orbs that burst into a spray on the way. |

- **Mixed:** the dummy stall's style row now has **Mixed** after Magic.
  Each dummy rolls its own style when it's added: a number from 1 to 100,
  1-33 melee, 34-66 ranged, 67-99 magic, and 100 rolls again. That's a
  third each. Switching the style row rolls the dummies already in the
  arena afresh.
- **Colours:** dummies that fight back glow in their style's colour on
  their eyes, rope bands and straw: **red** for melee, **green** for
  ranged, **blue** for magic. Their shots match.
- **Armor:** each hit counts as the style of the dummy that dealt it, so in
  a Mixed fight your armor meets each one as it should.
- **Sidesteps** (Firewall XP) now count only shots that were really going
  to hit you, so a ring of orbs going past doesn't pour out XP.

## Dummies that pick their patterns (new in v0.0.104)

Shooting dummies no longer take their patterns in turn. Each one **picks
the pattern it reckons is most likely to catch you**, and keeps switching
it up to trip you.

- **They read you:**
  - **Standing still:** bursts, spirals and clusters.
  - **Strafing round them:** fans and sweeping lines.
  - **Running or dashing:** shots that lead you.
  - **Close and level with them:** rings and spirals.
  - **Mid-range on the ground:** walls.
  - **Far away:** clusters, which spread wide.
  - **Far above or below:** never rings or spirals, which are level and
    can't reach you.
  - **Just hit:** they keep up the pressure.
- **They learn:** a pattern that hits you gets used more; one you sidestep
  gets used less. What they learn is shared between the dummies and fades
  over about 40 seconds.
- **They set you up:** follow-ups that punish how the last pattern made you
  move.
  - Ranged: a fan pushes you sideways into **leading shots**; a sweep makes
    you jump into a **burst**.
  - Magic: a wall funnels you into a **cluster**; a ring pushes you back
    into a **wall**.
- **They switch it up:** never the same pattern three times running, and
  patterns other dummies have just used count against them, so a group
  mixes it up. There's a dash of chance too, so you can't read them.
- All the weights are placeholders in `src/balance.rs`.

## Perfect dodges and adrenaline (new in v0.0.105)

The bullet-hell pass, R2 and R3.

**Perfect dodges.** Dash through a hit that would have landed (you're
invincible while dodging) and you glitch through it:

- the shot shatters into glyphs, a white ripple runs across the screen,
  time slows for a blink (0.12 s), and a bright chime plays;
- it trains Firewall, as dodging always has;
- it counts towards adrenaline (once per dash);
- it arms a **counter**: your next hit within 2 s does 1.5x damage, and so
  does every hit for 0.6 s after it, so a whole burst or combo counts.

**Adrenaline.** Break dummies without being hit to build it: five levels,
three points each. A break is a point, and so is a perfect dodge (once per
dash). **Any hit that gets through loses it all**; hits your shield soaks
or you dodge don't count.

| Level | Bonus (each level keeps the ones before) |
|---|---|
| 1 | Faster locks, stacks and refire (10%) |
| 2 | +10% damage |
| 3 | A quicker dash (cooldown 25% shorter) |
| 4 | +25% combat XP |
| 5 | +10% more damage, and locks and refire 10% faster again |

The meter (five gold pips) sits above your Bandwidth in the Colosseum. It
says COUNTER READY while a counter is armed. Crashing resets it.

## The level-20 abilities (new in v0.0.106)

Six more abilities work, one per combat skill, all cast with the free left
hand.

| Ability | Skill | How it works |
|---|---|---|
| **Exploit Lunge** | Intrusion | Your hand points at a lock (or the nearest enemy in view, up to 30 tiles) and you streak to it as wireframe light, untouchable on the way, landing a **guaranteed crit** with a white X and a big hit-stop. Works with any weapon. |
| **Short Circuit** | Overclock | A short lunge and an electric palm strike on what's in front. Orange lightning arcs to every enemy within 3 tiles of it, and **everything it hits is stunned for 1.5 s**: no moving, striking, winding up or firing, and a pattern under way stops. Stunned enemies crackle. |
| **Hex-Parry** | Firewall | A single bright hexagon opens on your palm for 1 s. **The first hit from in front does nothing at all**; the buckler shatters white with a bass drop, it trains Firewall, and **your dash is ready again**. |
| **DDoS Volley** | Ping | Bolts arc up from your palm and rain down over about a second **on each lock** (mid-sweep) or, with no sweep, where your crosshair meets the ground. A ring marks each zone. It reaches behind cover. |
| **Blink Script** | Scripting | A flick of the fingers: you vanish in purple code and reappear **4 tiles on, the way you're moving** (ahead if you're still; up or down too in flight). It stops short of walls. Not a dodge: no invincibility. |
| **Emergency Buffer** | Bandwidth | Palm to chest: a **green overshield of 25** sits on top of your Bandwidth (a green bar), soaking hits **from any side** for 6 s. The screen's edge shimmers green while it lasts. A hit it soaks doesn't cost you adrenaline. |

All the numbers are placeholders in `src/balance.rs`.

## The Packet Gauntlet (new in v0.0.107)

Guns don't fit a world made of data, so the **Packet Blaster is now the
Packet Gauntlet**. It works exactly as before (lock-on sweeps, bursts, snap
shots, refire pacing); only how it looks has changed.

- **The look:** copper plates over your right hand and fingers (silicon at
  the next tier), glowing cyan circuit lines, and an emitter ring round the
  index fingertip. The circuits and ring go dark while it recharges.
- **Finger guns:** wearing it, your hand makes a finger gun. The index
  finger points where you look, the other fingers curl, and the thumb
  stands up like a hammer. Each shot leaves from your fingertip, and the
  thumb snaps down and back.
- Your left hand stays free for abilities.
- **The Vector Rifle** (not built yet) is now the **Vector Gauntlet**, a
  heavier gauntlet for slow, piercing, single-lock shots.
- Saves carry over: your blaster is now your gauntlet.

## Glitch Needles (new in v0.0.108)

The **Pulse-Gauntlets** (Intrusion's fast, close-range, combo-building
weapon from the design bible, not built yet) are now **Glitch Needles**:
thin spikes of code flicked in close-range flurries, like claws made of
static. The Packet Gauntlet is now ranged's glove, so melee shouldn't have
one too. How the needles look and move gets decided when they're built.

## Compiler Core (new in v0.0.109)

The **Compiler Staff** (magic's heavy weapon from the design bible, not
built yet) is now the **Compiler Core**, because a rod doesn't fit
cyberspace any more than a gun does. It's an **orbital core**: a bright
orb over your palm, circled by smaller orbs that are your loaded spell
modules (and later your Encryption charges). For a heavy spell they
collapse into the core and it fires. It's the Syntax Wand's big sibling:
one orb, versus a core with satellites. Built properly later.

## Overclock gauge and script-chips (new in v0.0.110)

The two power resources from the design bible (roadmap D4).

- **The Overclock gauge** (melee). Every melee hit adds to it: blade cuts,
  dash-strike cuts, and melee abilities (Intrusion and Overclock ones).
  Heavier hits add more (6 per hit plus half the damage). Go 4 seconds
  without a melee hit and it slowly drains. Ranged and magic hits don't
  touch it.
- **The finisher.** When the gauge is full it flashes and pulses, the
  label reads FINISHER, and your next melee hit vents it: that hit does
  2.5x its damage, a shockwave hits everything within 3 tiles for three
  quarters of the hit and shoves it away, and steam glyphs burst out of the
  target with a heavy hit-stop and shake. The gauge empties. Later, the
  big melee abilities will spend part of it instead.
- **Script-chips** (Encryption charges). Carried like runes, in one stack
  in your inventory (a purple chip). Heavy spells and specials will burn
  them as they're cast. For now take 25 at a time from the **Magic stall's
  Supplies tab**, next to the energy cells; the Encryption skill will
  craft them later.
- **On the HUD:** an orange OVERCLOCK bar and a purple CHIPS count beside
  the adrenaline pips in The Colosseum (a row above them when the window is
  narrow). Once the Compiler Core is built, its satellites will show your
  charges too.
- Saves carry over (chips are saved from this version on).

## Melee dummies fight back (new in v0.0.111)

Melee dummies used to hurt only by touch, at most once a second, with no
wind-up and slower than your walk, so they were no threat next to the
shooters. Now, with damage on:

- **They hunt you** at 3.4 tiles a second (your walk is 3.0, your run
  5.4), whatever the stall's Movement setting. Harmless dummies still
  follow the setting.
- **They pick a move** the way shooters pick patterns. They read your
  distance, height, speed, strafing and dashing, learn which moves land on
  you, chain set-ups, and never use one three times running.
- **Every move winds up first** (a red glow and a low growl) and **marks
  where it will land** in steady red on the floor:
  - **Dash lunge** (from 2.5 to 10 tiles): it crouches back and a red lane
    lights up, following you for most of the wind-up and then locking. Then
    it bursts down the lane. Sidestep it, or dash through it.
  - **Leap slam** (4 to 13 tiles): a red ring marks the landing spot (under
    you) and dots trace its arc. It jumps, slams (a thud and a shake), and a
    **shockwave rolls out across the floor**. Get out of the ring, then hop
    or fly over the wave.
  - **Glitch-blink** (3 to 18 tiles): it flickers and jitters, vanishes,
    reappears behind you and swings. BEHIND YOU warns you.
  - **Combo** (up close): three quick swings, stepping in with each; the
    arc they cover is marked on the floor.
  - **Spin** (up close): a red ring round it, then it whirls, hitting
    everything inside the ring.
- Dodging any of them trains Firewall, as sidestepping shots does, and a
  dash through one is a perfect dodge.
- Ground dummies can't reach you high in the air; set them to Fly and
  they follow you up.
- All the numbers are placeholders in src/balance.rs (the M_ section).

## Teleporting mages and dashing rangers (new in v0.0.112)

With damage on (and whatever the stall's Movement setting), the shooters
now move like they mean it:

- **Magic dummies teleport.** After each pattern they flicker out in blue
  code while a **blue ring and pillar** mark where they'll reappear (half
  a second). They come back **24-29 tiles away**, the edge of your 30-tile
  lock-on, and **off to your side or behind you** (above you, too, if the
  dummies fly). From there their rings, walls and clusters deny you space
  and sneak hits in from where you aren't looking. INCOMING still warns you
  of shots from out of view. They also teleport to fix their distance if
  you get too close or too far.
- **Ranged dummies dash** to hold **12-18 tiles**, mid-range for your
  lock-on: away if you close in, towards you if you back off, and sideways
  to slip your sweeps. Each dash leaves a **green streak**. Dashes have **no
  invincibility**: you can hit them mid-dash.
- **Rangers spam their patterns:** half the rest between them (0.8 s).
- Shots now last 4.5 s, so a mage's bolts reach you from the edge of your
  lock-on.
- Dummies of every style now slide round the arena's centrepiece instead
  of getting stuck on it.
- Numbers are placeholders in src/balance.rs (TP_, DASH_BAND, R_DASH_).

## Tester round: abilities and the loadout wheel (new in v0.0.113)

**Controls**
- **Loadout wheel: hold Q** (rebindable in the options). A ring of your 8
  loadouts opens in the middle of the screen with the fight dimmed behind
  it. Push the mouse towards one and let go of Q to put it on; let go
  without pointing at one and nothing changes. While it's open the mouse
  picks instead of turning you.
- **Loadouts carry your hotbar now.** Saving a loadout saves the hotbar
  with it, and putting one on (wheel or F1-F8) brings it back. Loadouts
  saved before this version leave your hotbar alone until you save them
  again.
- **The lock-on circle is two-thirds the size**, to pick out single
  targets.

**Abilities**
- **Breach Thrust:** a punch with a short cyan light-blade jutting from the
  knuckles, like a katar, and a 3.5-tile lunge (was 2).
- **Exploit Lunge:** punches with the same fist-blade (it used to point).
- **Voltage Cleave:** reaches 3.5-5.5 tiles (was 2.5-4), and fading echoes
  trail its ring.
- **Short Circuit:** lunges up to 3.5 tiles to the nearest enemy in front,
  and the strike lands when the palm does (it used to land first). The
  thumb is tucked in.
- **Active Shielding:** fingers splayed, the hand rolled a little right,
  and an even hex panel (it used to taper towards the top).
- **Hex-Parry:** a bigger buckler, splayed fingers, and it now **catches a
  hit from any side**. A catch sends hexagons washing across the screen.
- **DDoS Barrage and DDoS Volley swapped names.** The level-10 cascade at
  your locks is now **DDoS Volley** (its hand sweeps right to left as it
  fires, with slimmer packets); the level-20 rain is **DDoS Barrage**.
  Saved hotbars keep the same ability.
- **Heat:** enemy heat holds 2.5 s and cools at 12 a second (was 1.5 s and
  20), and **Heat Spike stops its targets cooling for 4 s**.

**Music** builds up more slowly in a fight.

## A hotbar for each weapon style (new in v0.0.114)

- **Abilities need the right kind of weapon in hand.** Intrusion and
  Overclock abilities need a melee weapon (Data-Blade, Glitch Needles,
  Mainframe Maul), Ping abilities a ranged one (the gauntlets), and
  Scripting abilities a magic one (Syntax Wand, Compiler Core). Firewall
  and Bandwidth abilities (and Test Pulse) work with anything. The
  Abilities tab says which, after each ability's name.
- **Each style has its own hotbar.** Swap from a blade to a gauntlet and
  the bar shows the abilities you slotted for ranged; swap back and your
  melee ones return. No weapon has a bar of its own too.
- **Items stay put:** a slot holding an energy cell, an apple or chips
  shows on every style's bar.
- **Loadouts are gear only again.** v0.0.113 made them save the hotbar; now
  putting one on (F1-F8 or the Q wheel) changes the bar because its weapon
  does.
- **Old saves:** abilities already on your hotbar are sorted onto their
  own style's bar, so nothing is lost.

## Faster flight, calmer dummies, readable teleports (new in v0.0.115)

- **Flying is faster:** 10.5 tiles a second (was 6.5), and 14 sprinting
  (was 8.5), forward, back and strafing alike. Climbing and diving with
  Space and Ctrl, walking (3.0) and running (5.4) are unchanged.
- **Melee dummies rest 1.5 s between moves** (was 0.7 s).
- **Magic dummies teleport at most every 8 seconds**, and flicker for a
  full second first (was 0.5 s).
- **You can follow a teleport:** while a mage flickers, a trail of blue
  code arcs from it to where it's going, with packets running along it, and
  a big ring (with a second one closing in) and a tall pillar mark the
  spot. They hold steady, then flash just before it lands.
- **Fix:** at a stall, the "Took ..." message no longer sticks in front of
  the next item's description when you move to it.

## Stall messages on their own line (new in v0.0.116)

- At a stall, what just happened ("Took the Copper Data-Blade. Put it on
  from the inventory.", a dummy setting changed...) now shows **in green
  under the stall's title**, in place of its tagline, and never inside an
  item's description. Moving to another item clears it.
- The dummy stall now describes melee dummies as they fight (lunges, leaps,
  blinks, combos and spins, with red floor marks), and the Magic stall
  sells wands and cores.

## Transfer a save from an older version (new in v0.0.117)

Each copy of the game keeps its saves next to itself, so a new version
unzipped into its own folder starts without your game. To bring it over:

1. Unzip the new version **beside** the old ones (for example, in the same
   folder as "Livewire v0.0.116").
2. In the new version, choose **Load Game**, then **Transfer a save**.
3. It looks in the folder around the game and the version folders beside
   it, a few levels deep, and lists every saved game and autosave it finds,
   newest first, each with **the version that wrote it**, which slot it
   was, how long ago it was saved, and its summary. The highlighted one
   shows the folder it was found in.
4. Pick one: it's copied into this version's **Saved game** slot (if that
   already holds a game, it asks you to press Enter again first) and the
   game starts from it. Your old copy is left as it was.

Saves from before the current save format (v0.0.30 and older) are listed
but say they can't be loaded.

## Mixed dummies and locking fixes (new in v0.0.118)

- **Mixed dummies:** with 3 or more, there's always at least one of each
  style (melee, ranged, magic). Each still rolls a third each; if the rolls
  leave a style out, the newest dummy of a style there are two or more of
  takes the missing one instead. The dummies' dice are also seeded from the
  clock now: they used to start from the same place every time the game
  ran, so the first dummies you added came out the same each session.
- **Locking on, especially melee:** a target locks when the reticle is over
  any part of its body, not only its middle point. Up close, where a dummy
  fills much of the view, aiming at its head or shoulder now catches it
  (it used to miss, since the reticle got smaller in v0.0.113). Far away
  it still takes aiming right at it.
- **A slip doesn't reset the lock:** if a target leaves the reticle for a
  moment while you're both moving fast, it loses its lock progress
  gradually instead of starting over.

## Mixed dummies reroll when they respawn (new in v0.0.119)

- In **Mixed**, with respawn on, a dummy that rebuilds after you break it
  **rolls a new style** each time (a third each, as when it was added).
- With 3 or more dummies there's still always at least one of each style:
  if a dummy's new roll would leave a style with no dummy at all (it was
  the only one of its old style), it takes that style instead. The other
  dummies are never changed mid-fight.

## The casting hand lights up (new in v0.0.120)

The left hand casts the abilities, and now it shows it, in the colour of
the ability's skill (coral Intrusion, orange Overclock, blue Firewall, cyan
Ping, green Bandwidth, violet Scripting):

- **Circuit veins:** glowing traces run along the forearm, the back of the
  hand and the fingers whenever the arm comes up to cast, with bright
  fingertips. They flare when the ability goes off, burn brighter as
  Voltage Cleave charges, and glow steadily behind Active Shielding.
- **Gather:** sparks spiral in to the palm just before an ability goes off.
- **Glyph trail and afterimages:** the moving hand leaves a short wake of
  code glyphs, and fast moves leave thin, fading afterimages of the hand.
- **The release:** as the blow lands, a sigil (a ring of the skill's glyphs
  round a turning hexagon) bursts open in front of the hand, the picture
  punches in a little, and the screen's edges flash in the skill's colour.
- **Bigger gestures:** deeper wind-ups and longer follow-throughs on the
  cast moves.

With "Show your body" off in Settings the hand's light is hidden too.

## The level-30 wave (new in v0.0.121)

Six new abilities, unlocked at level 30 of each combat skill. Each is cast
with the left hand, which lights up in its skill's colour.

- **Packet Parry** (Intrusion, needs a melee weapon): the palm snaps up for
  a 0.4 s catch from in front, framed in coral, with a light-bracer along
  the forearm. A melee strike **or a shot** you catch is thrown back at
  whoever sent it: a wireframe echo of the strike, or the shot flying home.
  The attacker freezes in coral glitch, stunned for 1.5 s, and your next
  hit within 3 s is a crit (double damage, a big coral X).
- **Kinetic Slam** (Overclock, melee): the fist rises wreathed in orange
  lightning, you hop and drive it into the floor. An orange ring of glyphs
  rolls out with a hex ripple and glowing cracks, hitting and knocking back
  everything it passes. From a standing hop it reaches 3 tiles; each tile
  you fall adds 0.4 (up to 9) and more damage, so slam from a jump or a
  ledge. **In flight** it doesn't dive: a sphere of force bursts out round
  you (3.5 tiles).
- **Packet Filter** (Firewall, any weapon): the palm sweeps a blue scanline
  mesh across your view, and for 6 s damage of the style that last came at
  you (melee, ranged or magic) is cut by 60%. A faint grid in that style's
  colour edges the screen, filtered hits shred into glyphs, a hex badge
  counts down, and a blue wire lattice coats your body.
- **Tracer Lock** (Ping, ranged): point and fire a cyan tracer round at your
  lock, the target under your reticle, or the nearest. For 10 s it takes
  25% more damage from everything, it's **always first in your sweep** (it
  locks the moment you start one) and its lock never drops. It wears a
  spinning bracket, a cyan outline, a hex tag with TRACED and a timer, and
  a beam marker you can see through walls.
- **Infinite Loop** (Scripting, magic): your finger draws a circle in the
  air and a violet dome of looping code forms where you aim: on the enemy
  under your reticle, else where your aim meets the floor (up to 20 tiles),
  else in mid-air ahead. For 3 s enemies and their shots inside crawl at
  15% speed.
- **Surge Protector** (Bandwidth, passive): when a hit leaves you below 20%,
  a green shock-ring bursts out shoving enemies within 5 tiles away, your
  left hand snaps up, SURGE PROTECTED flashes, and a 20-point shield (shown
  as SURGE over the Bandwidth bar) holds for 6 s. Once a minute.

## The level-40 wave (new in v0.0.122)

Five new abilities at level 40, each cast with the lit-up left hand.
(Scripting's, Echo Call, waits for the spell compiler.)

- **Buffer Overflow** (Intrusion, melee): a quick fist-blade jab that
  lunges up to 3 tiles to reach your lock or the nearest enemy in front.
  The target overflows: coral garbage spills out of it, its outline
  glitches, glass cracks spread across it and glyphs leak off it. For 4 s
  it takes 30% more damage from everything (an OVERFLOW tag counts down).
  Once real enemies have guards and shields, it breaks those too.
- **Magnet Coil** (Overclock, melee): the palm thrusts out and orange
  lightning coils reach every enemy within 8 tiles, field lines bending in
  to the palm. The hand clenches and yanks them all into a heap 2.5 tiles
  in front of you, round a swirling well, dazed for a moment. Follow it
  with Voltage Cleave or Kinetic Slam.
- **Reflective Shell** (Firewall, any weapon): the palm pushes a mirrored
  hex dome open round you for 2.5 s. Every shot that hits it, from any
  side, bounces back at its shooter, rippling where it struck. Melee
  strikes still get through. (Packet Parry is the quick front catch with
  the stun and crit; this is for when you're surrounded by shooters.)
- **Rail-Ping** (Ping, ranged): hold the key to charge a finger gun (full
  in 1 s, held up to 3 s); cyan rings spin down the finger and a ring
  fills round the crosshair. Let go to fire a thick cyan rail beam wrapped
  in a spiral, through every enemy in line until it meets a wall. More
  charge, more damage (0.8x to 3x your max hit).
- **Data Recovery** (Bandwidth, any weapon): palm to chest, and half the
  damage you took in the last 5 s flows back in over 0.6 s, as green
  glyphs streaming from where the hits landed, filling the Bandwidth bar
  along a green segment. While it's ready, the bar shows a faint green
  ghost of what it would give back right now, so you can time it.

## The level-50 wave (new in v0.0.123)

Six new abilities at level 50.

- **Logic Bomb** (Intrusion, melee): the hand flicks a coral bug onto your
  lock (or the enemy you aim at). It clings with a big 3-2-1 countdown, a
  fuse burns down round the target's outline, and a bar fills as you feed
  it: every hit you land on it (from any weapon or ability) flares the fuse
  and sticks a glyph on. After 3 s it bursts for 60% of everything you
  dealt it meanwhile, plus a little, and the glyphs blow off.
- **Kernel Smash** (Overclock, melee): an uppercut with a long hit-stop.
  The floor round you erupts in glyph columns and blown-out hex plates,
  launching every enemy within 4 tiles 3 tiles into the air. They hang
  there for 1.5 s, slowly turning in orange lightning cages and unable to
  act, then drop. Shoot, cast or flying-slash them while they hang.
- **Sandbox** (Firewall, any weapon): a blue wireframe cube folds up round
  your lock (or the enemy you aim at) face by face, its walls scrolling
  with code. Inside, the target freezes grey like a paused picture, a play
  icon flickering, with a SANDBOXED countdown: for 3 s it can't act and
  can't be hurt. Then the cube shatters into hex shards. Use it to take one
  enemy out of a fight while you deal with the rest.
- **Ricochet Packet** (Ping, ranged): the hand snaps a spinning cyan prism
  into being over the palm (a small one spins beside the crosshair while
  it lasts). For 6 s, every Packet Gauntlet beam that lands zigzags on to
  up to 2 more enemies near it (within 6 tiles), each jump doing 70% of a
  fresh shot and flashing a diamond where it bounces.
- **Contagion** (Scripting, magic): the hand tosses violet spores onto an
  enemy. For 15 s it's infected: violet veins pulse over it and a ring over
  its head fills with its overheat. When it burns out, the spores burst and
  violet tendrils carry the burnout to every enemy within 4 tiles. Any of
  them infected too burns out in turn, so infect a few and watch it chain.
- **Fast Charge** (Bandwidth, passive): energy cells heal 25% more and the
  pause after one is halved; a green charge zips up the arm and along the
  Bandwidth bar.

## The level-60 wave (new in v0.0.124)

Six new abilities at level 60.

- **Multi-Thread Flurry** (Intrusion, melee): three fist-blade hits on your
  lock or the nearest enemy in front (lunging up to 2 tiles in). Each hit
  that connects makes the next come quicker. Every hit leaves a coral
  "thread" afterimage of the blade that cuts again a beat later (30% of the
  hit). An x1, x2, x3 counter pops beside the crosshair and coral speed
  lines thicken at the screen's edges.
- **Overload Execution** (Overclock, melee): the fist rises and your whole
  Overclock gauge pours into it as a glowing core, steam venting off the
  arm; then you lunge in and bring it down overhead. It hits for 1.5x your
  max with an empty gauge up to 4.5x with a full one. The target's armour
  plates crack off, the floor cracks under it, and for 6 s **its armour
  counts for nothing** (ARMOUR OFF): the combat triangle stops protecting it.
- **Quarantine Bubble** (Firewall, any weapon): plant a 6-tile blue hex dome
  where you stand for 8 s. Shots from outside stop dead on it (rippling
  where they die), your shots pass out, and enemies can't walk in. It stays
  put: step out and you lose its cover.
- **Port Scan** (Ping, ranged): the hand flicks and a cyan scanline sweeps
  across the view, locking every enemy in view up to your lock cap with a
  tick note and a port tag (:22, :443...), while ping rings roll out over
  the floor and a terminal readout scrolls PORT OPEN lines. If you're
  holding a sweep the locks join it for you to let go; otherwise it fires at
  them as soon as the scan finishes.
- **Hard Lock** (Scripting, magic): the hand thrusts out and clenches. Every
  enemy you've locked (or with no sweep, the ones in view up to your magic
  lock count) is stunned for 2 s, clamped in a violet wireframe padlock with
  chains of code across it, bars slamming down round it like a cell, a
  static flicker and a spinning busy ring.
- **Load Balancer** (Bandwidth, any weapon): for 8 s, each hit you take
  drains in over 3 s instead of landing at once. A striped amber segment at
  the end of the Bandwidth bar shows what's still coming, so you can heal
  ahead of it; the hit's packets drift round you and trickle in; a pair of
  green scales tips back and forth by the bar with its time.

## The level-70 wave (new in v0.0.125)

Six new abilities at level 70.

- **Race Condition** (Intrusion, melee): the hand clenches and for 2 s
  enemies and their shots crawl at a fifth of their speed while you move at
  full. The world drains to a cold tint with a coral rim (strong colours,
  like your hands and the glows, keep most of theirs), a slow heartbeat
  thuds, slowed things leave ghost trails, and a coral clock sweeps round
  the crosshair as the time runs out.
- **Chain Reaction** (Overclock, melee): for 8 s, enemies you shatter blow
  up in an orange glyph fireball with a shockwave ring, hitting everything
  within 3.5 tiles, and those blasts can shatter more. Enemies you've hurt
  show orange cracks, dashed orange fuse lines link enemies close enough to
  set each other off, and a CHAIN x2, x3... counter climbs by the crosshair.
- **Hardened Node** (Firewall, any weapon): palm to chest, and for 6 s you
  take 40% less damage. Blue hex armour plates your arms, a hex visor frame
  rings the screen's edges (ringing when hit), and each hit shows its
  reduced number with what it would have been struck through. It's also
  meant to stop stuns and knockback, which nothing can do to you yet; that
  part comes into play with real enemies.
- **Packet Intercept** (Ping, ranged): for 6 s your sweep locks enemy shots
  as well as enemies (cyan brackets show which). Let go and each locked shot
  is shot out of the air with a cyan pop, and every one takes 1 s off your
  other abilities' cooldowns.
- **Return Address** (Scripting, magic): pin a violet address into the
  floor where you stand (its 0x7FFE... address floating over it, with a
  beam you can see through walls, a faint ghost of you waiting there, and a
  tether from your hand back to it). Use it again within 10 s to dissolve
  into violet code and stream back, arriving with a pulse that knocks nearby
  enemies away. Its cooldown starts when you come back, or when the pin
  runs out.
- **Leech Link** (Bandwidth, passive): 3% of the damage you deal heals you.
  Thin green threads flick back from what you hit, the Bandwidth bar glints
  and green +numbers float up beside it.

## The level-80 wave (new in v0.0.126)

Six new abilities at level 80.

- **Phantom Thread** (Intrusion, melee): primes for 10 s (a red REC dot
  blinks by the crosshair). Your next Data-Blade dash-strike chain is
  recorded, each cut marked in coral, and half a second after the chain
  ends a coral wireframe copy of you runs it again, cutting every target for
  70% of your max with a rewind-glitch on each.
- **Turbine Spin** (Overclock, melee): for 2.5 s four glowing orange turbine
  blades whirl round you, with blade arcs and a swirl of glyphs over the
  floor, hitting everything within 2.5 tiles every quarter second. You can
  walk, run, fly and dash freely, but can't attack or use other abilities
  until it stops.
- **Payload Return** (Firewall, any weapon): a blue hex field in front of you
  soaks every hit from the front for 4 s, glowing brighter as its STORED
  count climbs. When it ends, or you press it again, a beam fires back at
  whoever hit it for double what it stored (shared between them). Its
  cooldown starts when it fires.
- **Sentinel Node** (Ping, ranged): toss out a floating cyan wireframe eye
  with a spinning ring, beside and ahead of you, for 15 s. It locks up to 3
  enemies within 12 tiles (cyan brackets and lock lines) and fires bursts
  of beams at them, its pupil turning to each.
- **Corrupted Sector** (Scripting, magic): at your aim (the enemy under the
  reticle, else where the aim meets the floor), the floor 4 tiles round
  breaks into violet glitching tiles with dead pixels and red error glyphs,
  with pillars of falling ERR at its edge and a heat haze over it, for 8 s.
  Enemies in it can't cool, and their overheat keeps building (their heat
  shown flashing violet) until they burn out.
- **Hot Swap** (Bandwidth, any weapon): slap a green cartridge into your
  wrist and get 40% of your Bandwidth back at once, with no pause and a
  green flash. 90 s cooldown.


## The level-90 wave (new in v0.0.127)

Six new abilities at level 90.

- **Privilege Escalation** (Intrusion, melee): for 8 s every blow you land
  adds 5% damage, up to +50%, climbing user > admin > root > kernel (shown by
  the crosshair) with ACCESS bars filling up the right edge. The casting
  fist pops up on each hit with its veins brighter and thicker, and at
  kernel a crown of glyphs turns over its knuckles. Get hit and it's lost:
  the bars shatter and ACCESS DENIED flashes.
- **Meltdown** (Overclock, melee): the fist hammers down, with hit stop,
  screen shake, sparks and debris, and a molten crater 3 tiles round opens
  in front of you: white-hot in the middle, cracked, ringed with turning
  warning stripes, with a reactor core at its heart and heat columns and a
  haze rising. Everything in it is hit, then keeps burning for 6 s while it
  stands in it.
- **Honeypot** (Firewall, any weapon): throw a gold wireframe decoy of
  yourself where you aim (up to 12 tiles). For 5 s enemies shoot at it
  instead of you, and shots within 14 tiles curve round into it; its BAIT
  count shows what it has soaked. Then it pops on enemies within 4 tiles of
  it for its own hit plus 1.5x everything it soaked.
- **Flood Protocol** (Ping, ranged): for 6 s, on every beat of the music
  (the kick, so it speeds up as you play harder; with the music off it
  keeps the same tempo), everything in view up to your lock cap is locked
  and fired at, with no sweep or release. A throbbing reticle, a ring
  sweeping out each beat, brackets on the locks, glyph torrents from your
  hand and a 12-tick beat bar show it.
- **System Restore** (Scripting, magic): while it's on your bar and ready, a
  violet restore point follows 4 s behind you with a trail back to it. Use
  it and you zip back along the trail through VHS rewind streaks, with the
  Bandwidth you had then (if it was more), and the screen redraws line by
  line from the top.
- **Failsafe Reboot** (Bandwidth, passive): once every 5 minutes a crash is
  stopped. The screen blinks black and green BIOS lines type out, you
  reboot on the spot with 30% Bandwidth, a green shockwave shoves enemies
  away, and nothing can hurt you for a moment. A FAILSAFE light by the
  Bandwidth bar shows it's ready, or counts down the 5 minutes.


## The level-99 capstones (new in v0.0.128)

The last ability of each skill, at level 99.

- **Kill Switch** (Intrusion, melee): needs a full Overclock gauge and
  spends it. A terminal prompt types over your lock (or the enemy you aim
  at). Below a quarter health it reads `kill -9 ... [Y]` and the target is
  erased line by line from the top, pixels falling off it, leaving a fading
  coral wireframe ghost. Anything healthier gets `EACCES`: a crit of 4x
  your max hit instead (bosses will too, once there are bosses).
- **Critical Mass** (Overclock, melee): needs a full Overclock gauge and
  spends it. Charge for 2 s (an orange core swells in your fist, the
  screen's edges heat up, the floor cracks round you, a whine climbs), then
  a white flash and a ring of light and dust tears out 20 tiles. Everything
  in it is hit for 2x your max, flung up and knocked flat on its back for
  2 s with dizzy glyphs circling.
- **Air Gap** (Firewall, any weapon): 3 s of total immunity. A ring of
  severed, sparking cables surrounds you; enemy shots within 4.5 tiles
  vanish with a NULL pop; enemies are pushed back out; the view's edges go
  grey and an OFFLINE tag counts down.
- **Broadcast Storm** (Ping, ranged): every enemy in view is locked, with no
  cap (a BROADCAST tag, radio rings and signal arcs between them), and on
  each of the next three beats of the music a column of beams rains down on
  every lock.
- **Blue Screen** (Scripting, magic): spends 10 script-chips. Every enemy in
  view freezes on its own little blue screen, then they burn out one after
  another, nearest first.
- **Five Nines** (Bandwidth, any weapon): for 8 s you regenerate 3% of your
  Bandwidth a second, every other heal is doubled and cells cause no pause.
  UPTIME 99.999% shows by the glowing green bar, with green 9s drifting up
  the screen's edges.


## The spell compiler (new in v0.0.129)

**Compiling.** The Magic stall in The Colosseum has a **Compiler** tab.
Pick one part from each of three columns: an **Element** (what it does), a
**Form** (its shape) and a **Delivery** (how it gets there). Locked parts
show the Scripting level that unlocks them. As you pick, the line of code
types itself out, and a live preview shows the spell with its level,
damage, chip cost and cooldown. Press Enter (or click the name box) to type
a name, then press **COMPILE**. The spell goes into your spellbook, and onto
an empty hotbar slot if you're holding a magic weapon.

**Parts by Scripting level.** Thermal, Bit and Touch come at 1. After that,
one of each slot unlocks per round, simplest first:

- Ranged 4, Bolt 8, Cryo 13 (these work now);
- Beam 19, Channeled 26, Arc 33;
- Nova 41, Self 49, Corrupt 58;
- Remote 67, Swarm 78, Void 92 (these come in later rounds).

**Casting.** Spells need a magic weapon in hand and go on its hotbar. The new
**SPELLS** tab in the inventory lists your spellbook: drag a spell onto the
hotbar or press a number key, and press Delete to remove one. Each cast
costs **script-chips**: 1 for a Bit, 2 for a Bolt.

- **Touch** strikes with the palm and bursts on contact, in a short cone in
  front of you. It hits harder than Ranged, to make up for the risk.
- **Ranged** flies from the palm at the enemy under or nearest your
  crosshair.
- **Bit** is a fast needle spark at one target. **Bolt** is a slower sphere
  in a spinning shell of glyphs that bursts on what it hits and splashes
  anything near.
- **Thermal** heats its target towards burnout and leaves it smouldering.
  **Cryo** slows its target and the shots it fires by 40% for 2 s, and
  cools it down, with frost creeping over it.

**Echo Call** (Scripting 40) now works: your next spell casts twice, the
second time from a ghostly violet copy of your hand, for free.


## Spell parts, round 1 (new in v0.0.130)

Three more compiler parts work now.

- **Beam** (Form, Scripting 19): fired as Ranged, an instant line straight
  out from the palm that pierces everything along it (3 chips).
- **Channeled** (Delivery, Scripting 26): hold the spell's key to keep
  casting for up to 3 s, spending the spell's chips every second. Bits
  stream out at what you aim at; a Bolt grows in the palm and flies when you
  let go (up to 3x as strong); a Beam keeps flowing where you look. You can
  move freely while holding. A spinning glyph ring, a time-left meter and a
  trembling hand show it.
- **Arc** (Element, Scripting 33): lightning that stuns its target for
  0.6 s and jumps to one more enemy within 4 tiles for half damage.

## Spell parts, round 2 (new in v0.0.131)

Three more compiler parts work now.

- **Nova** (Form, Scripting 41): an expanding ring that hits everything it
  crosses, once each (3 chips). Fired, a small orb flies to the enemy you
  aim at and bursts into a ring. By Touch, a palm slam sends the ring out
  from what you touched. Held (Channeled), rings pulse out every 0.5 s where
  you aim, each wider and harder, with a big one when you let go. The ring
  is a bright band of light, the view rippling as it passes.
- **Self** (Delivery, Scripting 49): centred on you. A Bit zaps the nearest
  enemy within 5 tiles, a Bolt bursts on everything within 2.5 tiles, a
  Nova rings out from you. Both hands slam together, a rune circle flashes
  under you and the view flashes the element's colour.
- **Corrupt** (Element, Scripting 58): poison. Each hit adds a stack (up to
  5, 4 s each) that eats at the enemy, makes its attacks 5% weaker per
  stack and stops it healing. When it dies its stacks spread to everything
  within 4 tiles. Green glitch glyphs crawl over it with a ROT xN counter,
  code drips off it into a puddle, and its body flickers.

## Spell parts, round 3 (new in v0.0.132)

The last three compiler parts work now, so every combination can be compiled.

- **Remote** (Delivery, Scripting 67): goes off right where you aim, on the
  enemy under the crosshair or the floor or wall you look at. A reticle
  snaps on and the spell drops out of the air: a Beam falls as a column, a
  Nova rings out from the spot, a Swarm bursts out from it.
- **Swarm** (Form, Scripting 78): five homing packet-bugs (4 chips) that
  spread across the enemies in view. Held, they keep pouring out. On
  yourself (Self), they circle you for 6 s and dart at enemies and enemy
  shots that come close.
- **Void** (Element, Scripting 92): pulls nearby enemies in towards the hit,
  gives you back chips (up to half of what Void spells cost), heals you 10%
  of the damage, and makes what it hit act 40% slower for 3 s. A black hole
  where it hits, drain threads back to your hand, and hollowed-out enemies.


## First Capture, Boot and Death sequences (new in v0.0.133)

Green terminal text now prints at the top left of the screen, like a real
boot log, at three moments:

- **First Capture**, on every New Game: on black, the AI's emergency neural
  capture, with an electrical zzzttt while the mind is mapped.
- **Boot Sequence**, every time the game loads (after First Capture, a
  loaded or transferred save, and a crash). On the "Calibrating optical glyph
  matrix" line, the world appears behind it and sharpens from 32px.
- **Death Sequence**, on every crash: a kernel panic while the view coarsens
  to 32px and fades to black, then CONNECTION LOST, then the Boot Sequence.

The Boot Sequence's COHERENCE line counts the deaths in your save
(99.99999994% with none, 0.00000001% less for each). Hold any key or the
mouse button to race through a sequence; they can't be skipped.


## Stand still means still (new in v0.0.134)

Bug fix from tester feedback: dummies set to **Stand still** with damage on
used to keep moving with their movement abilities. Moves are now split into
attacks and **movement abilities** (the melee lunge, leap slam and
glitch-blink, the mages' teleport and the rangers' dash). A dummy set to
stand still never uses a movement ability and never hunts you: it fights
from where it stands, with melee combos and spins up close and shooters
still firing. Every other Movement setting works as before.

## Animation feedback (new in v0.0.135)

From the testers' notes on every ability's hand animation.

- **Fingers stay on.** Tester report: on Race Condition, Privilege Escalation, Magnetic Coil, Hard Lock and Return Address's trigger the fingers vanished before the hand. A closing fist bent them backwards out of sight. Now the hand comes up open, closes into a fist that turns thumb-up so you see the curled fingers, and when a cast ends the arm eases down from where it was instead of vanishing.
- **Pointing with the index finger.** Tracer Lock, Kill Switch, Corrupted Sector, Contagion and Exploit Lunge point with the index finger, the thumb tucked away, the hand straight on with the arm (no bend at the wrist). Infinite Loop draws its circle the same way, a little slower (0.8s), the hand moving with the arm.
- **Rail Ping and DDoS Barrage.** Rail Ping is a finger gun with the index and middle fingers out, one over the other. DDoS Barrage is turned the other way round: the thumb on the inside, the palm opening forward as it lets go.
- **Bigger, closer hands.** Phantom Thread, Packet Intercept, Sentinel Node and Return Address flick closer to you and nearer the middle. Hardened Node, Data Recovery, Load Balancer and Five Nines press closer and higher. Blink Script sweeps right across, Logic Bomb snaps bigger and further right, and Port Scan's hand travels from far left right across.
- **Fists that mean it.** Emergency Buffer holds an open palm up to you, then clenches it. Chain Reaction comes up open, palm up, and closes into a fist. Kernel Smash sweeps up and round to the left with the fist straight on the arm. Multi-Thread Flurry punches from a different angle each time.
- **Slams.** Kinetic Slam raises the fist, then drives the whole arm down with the hand opening flat. Overload Execution summons a hammer made of glyphs into your fist, raises it, swings it down to the bottom of the view and holds it there.
- **Critical Mass, Ricochet, Flood, Hot Swap.** Critical Mass charges with the fist straighter on the wrist and throws with the thumb spread wide. Ricochet Packet's hand stops lower, its prism level with the crosshair. Flood Protocol holds the palm up the whole time with a diamond floating over it that swells on every beat. Hot Swap's hand reaches over and grabs your weapon arm's wrist.
- **Effects.** Race Condition's clock is a hot red-orange with the time left swept round it. Privilege Escalation's read-outs are a saturated red. Phantom Thread's REC is three times the size (four at 1080p) and its echo half again as big and bolder. Turbine Spin's blades sit higher and your weapon is put away while they spin. Air Gap has 24 cut ends instead of 16, slowly turning round you.

## Cyber Flow, and animation feedback round 2 (new in v0.0.136)

New combat music, and the testers' second round of notes on the ability hands.

- **New combat music: Cyber Flow.** Dark, heavy industrial in E. A distorted drum loop in a big dark room carries it, with a grinding wall of noise-guitar over dark chords, a throbbing sub bass, and chugging stabs that break through when the fight is hottest. Now and then the loop stutters, a glitch of the net.
- **The calm.** Out of a fight it's distant machinery: a slow, low double thump like a heartbeat, soft ticking, and a far-off clang of metal every few seconds. No drones, hums or voices.
- **It follows the fight.** As a fight heats up the layers swell in one at a time, slowly (the kick, the guitar wall and bass, the full kit, then the stabs). The tempo follows how hard and fast you play, gliding between 85 and 160 BPM.
- **Easy on the ears.** Nothing high or drawn out rings on, nothing thrums or beats, and the calm stays out of the deep sub-bass. The old darksynth music is set aside for later.
- **Left hands look like left hands.** Emergency Buffer, Honeypot and Data Recovery now show the back of the hand, thumb on the right, so they read as a left hand. Emergency Buffer turns thumb-up as it clenches.
- **Hot Swap.** The left hand reaches over onto the weapon wrist and holds it for half a second before letting go, so you can see what happened.
- **Infinite Loop.** The index finger points straight down at the floor and the arm draws its circle level with the floor.
- **Short Circuit.** The thumb lies straight along the hand instead of folding in front of the palm.
- **Kernel Smash.** The elbow bends more, so the fist rises nearly straight up the screen with the forearm under it.
- **Turbine Spin.** The blades are narrow and sharp, pointing out from you, instead of wide ovals.

## Port 80, the first town (new in v0.0.137)

Your front door now opens onto Port 80.

- **The door.** The apartment is as it was, except the computer is just a computer for now. The front door stands open, its red portal behind it, and it leads into town.
- **The canyon.** Port 80 is a canyon about 100 tiles across and 800 long between two cliffs of dark, stacked blocks, grimy and stained, full of windows. Most are dark. Thousands are lit and flicker, so from far off the cliffs shimmer like a sea of stars. Now and then someone moves behind a lit window.
- **No top and no bottom.** The cliffs never end. Below is a pale blue haze; data drifts down through the air like snow. Fall or fly far enough, up or down, and you come back round (you fall no faster than a limit).
- **Your door.** You step out of your own door onto a walkway on the east cliff, its red portal behind you to go home.
- **Getting around.** A walkway of steel grating runs along each cliff at street level, with a rail. Two sagging bridges cross the gap. Three data lifts (columns of pale light up the cliffs) carry you to the high ledges: stand in one, hold jump to rise, crouch to sink, let go to hang there. You can still fly anywhere.
- **The stores**, each cut into the rock with its own look: Script Kiddies (magic: a grimy violet-neon alley full of stickers), Kernel Cache (blades and armour: an armoury with a raised blast door and a forge), Packet Drop (ranged: a green-neon gallery with a firing lane and targets hung on a cable across the gap). These three open their shops.
- **Not open yet** (they have their looks and say so): The Toolkit (general store), Data Dump (mining and smithing), Energy Exchange (food and drink, remnants drinking inside), Root Directory (estate agent), SysAdmin Terminal (Execution), and The Repository, the bank, high on the west cliff behind pillars and a huge round vault door. Somewhere low in the west cliff there is a locked hatch.
- **The test gate.** The Garden and the Colosseum are behind a gate on the west cliff, across the first bridge from your door. Pick one at its terminal and the gate opens; their portals bring you back to the gate, which shuts behind you.
- Saves remember where you are in town and which test the gate is open to. Older saves still load (a save at home opens with the door open onto town).

## Save transfer fix (new in v0.0.138)

Tester report: unzipping straight into Downloads makes a "Livewire" folder, and the next version a "Livewire (1)", and Transfer a save stopped finding the old game.

- **The zip's folder has the version in its name** ("Livewire v0.0.138"), so every version unzips into its own folder next to the others.
- **Transfer a save searches nearest first.** It starts two folders up from the game; when that's a whole home folder, a big folder elsewhere could use up its search before it reached the old version beside this one. Now the folders closest to the game are always searched first, so it finds old versions in "Livewire", "Livewire (1)" and so on.

## Smooth Boot Sequence (new in v0.0.139)

Tester report: on a New Game, partway through the Boot Sequence the game lurched and froze, then carried on and the Boot Sequence finished and left the screen in a rush.

- **The graphics card starts up in the background** as the game opens, while the title screen is up, instead of on the world's first frame. On some machines getting it ready (compiling its shaders) takes seconds, and that was the freeze, landing right on the Boot Sequence's "Calibrating optical glyph matrix" line where the world first appears.
- **Nothing waits for it.** If the card isn't ready yet when the world appears, frames are drawn on the processor until it is, so First Capture and the Boot Sequence always play through smoothly.

## Port 80 rebuilt: the ring, the court and the Digital Garden (new in v0.0.140)

Port 80 is rebuilt to the new layout, and it's huge: about 2,400 tiles across, with room for quests and people later.

- **The ring.** A square canyon 300 tiles across runs all the way round a great block of rock. The ways out of town are two gaps in the outer cliff, at the top left and the bottom right.
- **The court.** Inside the block is a court about 680 tiles across. Two passages reach it from the ring: one from the east, in the upper part, and one from the west, in the lower part. The court's cliffs have far more overhangs jutting out, walkable fire escapes zigzagging up with a lit door and a caged bulb at every landing, and balconies leaning out towards the garden.
- **The Digital Garden.** In the middle of the court, a pillar rises from the depths, with the garden on top at street level. It has one big holographic tree in green and cyan (solid glow, scanlines), about 1,000 holographic flowers, glowing grass, and cyan paths in rings round the tree and out along four spokes. Four bridges cross to it from the court's cliffs.
- **Your door** is in the court's east cliff, facing the garden.
- **The stores** are scattered about: Script Kiddies on the court's west cliff, Energy Exchange on its east cliff near your door, Kernel Cache, The Toolkit, Data Dump and Packet Drop round the ring, and the bank, the SysAdmin Terminal and Root Directory up their lifts on high ledges round the ring.
- **The Darknet Broker** keeps to the most out-of-the-way spot in town: the back of a narrow crevice off the far bottom-left corner of the ring, 150 tiles below the street. The only way down is a lift beam from the walkway: crouch to sink.
- **The test gate** is on the ring's outer west cliff.
- **Bridges** cross the ring in eight places, and the cliff is flat where they land. You step up the small lip where a bridge meets the garden.
- **Big-map engine work.** The engine now keeps what's in each tile in one packed list, and each light remembers only the tiles round it, so a town this size loads in about half a second. Saves made in Port 80 store the explored map compactly.
- Saves carry forward. A save made in the old Port 80 puts you at your door.

## Routing and the garden course (new in v0.0.141)

Routing (Livewire's Agility) now trains, ready for the area travel map coming next.

- **Getting around pays.** Every tile you cover yourself, on foot or flying, earns a little Routing XP, paid in lumps of 10.
- **Port 80's ways across pay more:** crossing a bridge end to end (the longer the bridge, the more), walking a passage between the ring and the court, and riding a data lift from one end to the other.
- **The Routing course.** A lap of twelve glowing checkpoint rings flown round the Digital Garden's tree, about 30 seconds a lap. It teaches flight movement:
  - **Gold rings:** fly or dash through. The first few are spaced as a dash chain, a dash each time your dash comes back.
  - **White rings,** lying flat and stacked up beside the trunk: look up and dash straight up through them.
  - **Magenta rings,** lying flat, one above the other: double-tap Space to stop flying, fall through both, and press Space to fly again before you hit the grass. They only count with flight off.
- Fly through the first ring to start a lap. A faint line of dots runs from you to the next ring, and the lap timer, rings and your best time show at the top. Each ring bursts into sparks as you pass it.
- Each ring pays 10 XP, and finishing a lap pays a bonus: quicker laps pay more. Skip a ring and it vanishes, and the lap pays less and can't set a best time. A lap left for 2 minutes is given up.
- **Travel speed by Routing level** is set and shows in Routing's unlock list: x10 at level 1, x15 at 10, x20 at 20, x25 at 30, x30 at 40, x40 at 50, x50 at 60, x60 at 70, x70 at 80, x85 at 90 and x100 at 99. It comes into use with the area travel map.
- Your best lap is kept in your save.

## The area travel map (new in v0.0.142)

Getting around a town as big as Port 80 is now quick, with an area travel map.

- **V opens the world map.** It's a placeholder for now and says so. Press **O** there for the **area travel map**.
- **You look down on your part of town from above.** The cliff between the camera and you is cut away to just under your feet, so nothing hides you. The depths below the town are left to the haze, so the walkways, bridges and the garden stand out against it. A cyan ring and a beam of light mark where you are.
- **Moving the view:** the mouse wheel zooms, and holding the middle mouse button turns the view round you (above and to the sides, never under the ground).
- **Names over the places:** the stores and the bank, the landmarks (the Digital Garden, your door, the test gate and the Routing course) with how far away each is in tiles, and the two ways out, at the edge of the screen when they're out of view.
- **Click a spot to travel there.** An X marks it and a stream of data runs to it, with packets racing along. You then travel there fast:
  - **Roads** follows the walkways, bridges, passages and lifts.
  - **Free** flies a straight line. If rock is in the way, it follows the Roads and says so.
- **Travel speed** has - and + buttons, up to your Routing top speed (x10 at level 1 up to x100 at 99). x1 is a run. At x10, your door to the test gate takes about 40 seconds.
- **WASD still moves you,** flying at the travel speed, with Space and Ctrl for up and down. It cancels a journey.
- **The panel**, in the game's terminal style, shows where you are and your journey with a STOP button. It also has the speed, Roads or Free, WORLD MAP, and RETURN. O or Esc closes the map.
- **Fast travel trains Routing** too, at a lower rate per tile than covering the ground yourself.
- V and O can be rebound in the keybinds menu.

## Travel map fix (new in v0.0.143)

- **Holding the middle mouse button now turns the area travel map's view.** It didn't before: the map frees the pointer so you can click, and a free pointer's movement wasn't being read. Now, while you hold the middle button, the pointer is held still and hidden, like mouse look, so the view keeps turning however far you drag. Let go and the pointer is back where it was.
- Drag left and right to turn the view round you, and up and down to look from lower or higher above you (never under the ground).

## Travel map: fly anywhere, click a name (new in v0.0.144)

- **Click anywhere and you go there.** Clicking where there's nothing to land on used to say "Nowhere to stand there". Now you fly there anyway. Over open air, you go to the point at your own height under the pointer and hang there in the air. If the pointer is on a cliff face, you stop in the air just in front of it.
- **Click a name to travel to its place.** The stores and the bank, the Digital Garden, your door, the test gate, the Routing course and the ways out (even from the edge of the screen) can all be clicked. A name lights up when the pointer is over it.

## Lighter on your computer (new in v0.0.145)

Found in testing: looking down on the Digital Garden from the area travel map ran a PC flat out until it overheated. The garden was the heaviest thing in the game to draw (a thousand flowers, a big tree and a wide light casting shadows through all of it), and the map's view from above put the whole screen on it.

- **The Digital Garden is gone.** The tree, the flowers, its light, the pillar it stood on and the four bridges to it are all removed. The middle of the court is open air, like the ring. The Routing course's rings stay where they were, flown round open air now.
- **Keep it cool, on by default** (Settings > Display): the game runs at most 45 frames a second, and auto detail never goes finer than 6px cells, so it never runs the computer flat out. Turn it off for 60 fps and the finest detail.
- **A lighter travel map:** while the world map or area travel map is open, the game runs at 30 frames a second, draws the map at 8px cells or coarser, and skips shadows.
- **Cores left free:** drawing on the processor never uses every core. A quarter of them (at least two on a 4-core machine or bigger) are always left for the rest of the computer.

## The safety guard (new in v0.0.146)

Livewire now watches your computer while it runs and never pushes it too hard.

- **It reads temperatures and memory** every two seconds, where the computer allows it without special rights. That's the CPU (or board) temperature and the graphics card's temperature (the same reading Task Manager shows) on Windows, the hardware monitors on Linux, and free memory everywhere.
- **Warm** (CPU 85°C or graphics card 83°C): the game eases off to 30 fps with coarser cells and no shadows, says so, and goes back to normal once things are 6°C cooler.
- **Too hot** (CPU 95°C or graphics card 90°C): the game stops drawing the world and shows a COOLING DOWN screen with the temperatures until they fall, then carries on by itself. Esc still opens the menu to save and quit.
- **A graphics card watchdog:** if the card takes far too long over frames, the cells get coarser for the rest of the session. If it nearly stalls twice, the game switches to drawing on the processor, long before Windows would have to reset the card's driver.
- **Always on, whatever the readings:**
  - **The frame rate is always capped:** 60 in play, 30 in menus and on the travel maps, and 10 when the game is in the background.
  - **No busy-waiting:** the game sleeps between frames instead of spinning a core.
  - **Spare cores:** half of the processor's cores are always left free (since v0.0.147; a quarter before).
- **Low memory** (under 1 GB free) shows a warning.
- **System health readout:** press **F9** (or turn it on in Settings > Display) to see the CPU and graphics card temperatures, free memory, Livewire's own memory use, the frame rate and the guard's state. It also shows by itself whenever the guard is easing off.
- **Keep it cool** is still there (45 fps, no finer than 6px) but now **off by default**: with the guard watching, machines that can manage it get 60 fps and 2px cells again.

## A CPU budget (new in v0.0.147)

Big games put nearly all their heavy work on the graphics card. Livewire started as a processor (CPU) renderer, so on some computers it could hold every core at full load, the way a stress test does. This version makes sure that can't happen.

- **Half the processor at most.** Livewire measures its own share of the processor every two seconds (all cores together). If it stays over 50% for about four seconds, the cells get one size coarser. If they are already at 8px, the frame rate drops to 45, then 30. It steps back one size at a time once the step back would still fit well under the limit. This works on every computer, including ones that report no temperatures.
- **Half the cores.** Drawing on the processor uses at most half of the cores (never more than 8), so the rest of the computer always has room.
- **It's quiet.** The budget doesn't pop up or show messages. Press **F9** to see it.
- **What's drawing.** The F9 readout has two new lines:
  - **Drawing:** the graphics card (trace + paint, or trace only), or the processor and why (the card is off in Settings, no usable card was found, the card is still starting, or the guard turned it off).
  - **Livewire CPU:** the game's share of the processor against the 50% limit. It turns amber, with the guard line saying CPU LIMIT: EASING OFF, while the budget is holding the game back.

Next: moving the whole picture onto the graphics card (tracing, painting and showing the frame), so the processor only runs the game itself.

## The graphics card draws the whole picture (new in v0.0.148)

The first of two steps moving Livewire's drawing onto the graphics card, the way big games work.

- **The card draws the glyphs too.** Until now the card worked out what each cell sees and its colour, then sent all of that back to the processor, which drew every glyph across many cores. Now the card picks the glyphs and draws every pixel as well (including Port 80's falling data and the Colosseum's petals). The processor only copies the finished picture and runs the game itself.
- **It looks exactly the same.** The card follows the same rules as the processor, checked pixel by pixel in the tests.
- **Older cards:** if a card can't do the new step, the card works out the picture and the processor draws the glyphs, as before (under the CPU budget).
- **Your settings are yours.** The safety guard no longer changes the frame rate, detail or shadows by itself. Its guard rails limit how much of the computer the game may use instead. If the game reaches them it rests between frames and runs slower, and lowering the graphics settings is your choice:
  - **CPU budget:** at most half the processor. Over it, the game rests longer after each frame until it's back under.
  - **Warm** (CPU 85°C or card 83°C): the game rests as long as each frame took to make, so it does at most half the work. It says so.
  - **Too hot** (CPU 95°C or card 90°C): it runs at a crawl (nine parts rest to one part work) and says so. The cooling-down screen is gone: the game never stops by itself.
  - **Always:** never more than 60 fps (30 in menus, 10 in the background), sleeping between frames, at most half the cores when the processor draws.
  - **The card's work comes in pieces:** each frame is sent to the card in pieces of rows, sized so none runs long. Windows resets a graphics driver that's busy on one piece of work for 2 seconds, so this keeps that from ever happening. (This replaces the old watchdog, which made the cells coarser or switched to the processor.)
- **The travel map** plays at your own settings now (60 fps, your cell size, shadows).
- **F9** names the card on its Drawing line, e.g. "Graphics card (full, NVIDIA GeForce ..., Dx12)".

Next (v0.0.149): the card sends the finished picture straight to the screen, synced to your monitor, so even the copying leaves the processor.

## The card shows the frames (new in v0.0.149)

The second step of moving Livewire's drawing onto the graphics card, plus two more improvements.

- **The card puts each frame on the screen itself.** The world it draws stays on the card. The processor only draws the HUD, menus and effects, as a layer the card lays over the world. The whole picture is no longer copied back to the processor and out to the window every frame. It looks the same; the tests check the card's composed frame against the processor's.
  - A few ability effects need the world's own pixels (Race Condition's cold tint, the heat hazes, System Restore's wipe, Air Gap's grey edges, Failsafe Reboot's dimming): on the frames they run, the world is fetched from the card first.
  - Screen shake and the punch-in when an ability goes off are done on the card.
  - If the card ever can't show a frame, the processor shows it the old way.
- **Vsync** (Settings > Display, on by default): frames wait for the monitor's refresh, so there's no tearing. Off: Livewire's own 60 fps limit only, which can tear. Never more than 60 fps either way. On monitors faster than 60 Hz, 60 fps with vsync can judder slightly; try it off if it does.
- **Faster across open air:** rays check 32 x 32-tile squares before the 8 x 8 blocks inside them, so they cross big empty stretches (Port 80's canyon, the court, the sky) in big jumps. In Port 80 that's about half the steps, with exactly the same picture.
- **Reconnecting to the card:** if the graphics driver is reset, Livewire waits a moment and reconnects (up to three times a session), drawing on the processor meanwhile, instead of staying on the processor for the rest of the session. It says when it does.
- **F9** says "on screen" when the card shows the frames; the stats bar says "gpu full+screen".

## Presets, a settings recommendation, and lighter on memory (new in v0.0.150)

- **Graphics presets** (Settings > Display): **Low, Medium, High, Ultra**. Each sets the cell size and the shadows:
  - Low: 6px, no shadows.
  - Medium: 4px, faster shadows.
  - High: 3px, full shadows.
  - Ultra: 2px, full shadows.

  Choosing one turns auto detail off, so the detail stays what you chose. Change anything afterwards and the preset shows as Custom.
- **Recommend settings** (a button in Settings > Display, never runs by itself): a short test draws a busy view of Port 80 at each preset, lowest first, and stops at the first one that can't keep up. It suggests the finest preset that keeps each frame within about 85% of a 60 fps frame and shows each preset's frame rate. You choose: the suggestion, another preset, or keep your settings. It draws one test frame per game frame, so the frame rate limit and the guard rails hold while it runs.
- **Max frame rate** (Settings > Display): 60, 45 or 30 fps while playing. Never more than 60.
- **Lighter on the graphics card's memory:** its buffers are sized to what they need (a quarter extra, so resizing the window doesn't remake them) instead of rounded up to double, and the buffers for copying pixels back are only made when they're used. **F9** shows how much Livewire holds on the card. A 1 GB ceiling it never goes past (it normally needs about 100 to 300 MB); past it, the glyphs would be drawn on the processor instead.
- **Quiet in the background (Windows):** while you're alt-tabbed, Livewire asks Windows for efficiency mode (EcoQoS: its most efficient cores and clocks), and goes back to normal when you return. Its sensor readings always run that way. Task Manager may show the green leaf while it's in the background.

## Trace part of the picture, and cached lighting (new in v0.0.151)

Two settings in Settings > Display that trade a little exactness for less work on the graphics card (they do nothing when the processor draws).

- **Trace part of the picture:** Off (default), Half or Quarter.
  - **Half** works out a checkerboard of cells each frame; **Quarter** one cell in every 2 x 2.
  - **Standing still**, the other cells keep what they had, so within 2 (or 4) frames the picture is complete and exactly the same as with it off.
  - **Moving**, the other cells copy a neighbour worked out this frame, so nothing smears or trails, but the glyphs can look a little doubled.
  - Port 80's falling data and the Colosseum's petals are laid in fresh every frame.
  - It's roughly half (or a quarter) of the card's tracing work.
- **Cached lighting:** Off (default) or On.
  - Torch shadows on walls, floors and ceilings are remembered where they fall, in spots 1/16 of a tile across, instead of worked out again every frame. Props keep their exact shadows.
  - The cache empties itself when a door moves or something is picked up.
  - Shadow edges come out a touch smoother (outdoors they're slightly grainy without it); everything else looks the same.
  - It's off for now: in testing on a software card it was faster indoors but no faster in Port 80. Try it on your card and compare the fps in F9.

## The Neighbourhood (new in v0.0.153)

The first of Localhost's level 1 to 10 zones. The others follow in this order: Router Docks, Signal Marsh, Cache Fields. Each zone will get at least one way to train every non-combat skill; those come next, round by round (gathering, then crafting, then Architecture, Hacking and Routing).

- **Getting there:** fly or walk out of Port 80's **bottom-right way out**. The canyon opens straight onto it, with no loading. The big cable comes down to a pylon on the green where you arrive. On the area travel map it's "The Neighbourhood".
- **The island:** about 600 tiles across, at Port 80's street level, with Port 80's outer cliff towering along its north side. The other edges are ragged and drop into the same endless haze. Fall off, and when you come round you're back over its land.
- **The streets:** a grid of suburb blocks. Five streets each way, with pavements, kerbs, dashed lines down the middle, street lamps, and a gutter of flowing light along every kerb, with packets riding it. The middle street is the avenue straight out of the canyon.
- **The homes:** about 300 glitched real houses on their own lots.
  - Pitched or hipped roofs, porches with posts and a front door, chimneys, fences, front paths and driveways.
  - Each house is a different faded colour, like an old photograph.
  - Some panels of wall haven't rendered and show as a glowing wireframe; some flicker.
  - Some windows are lit warm (remnants will live there later); the rest are dark.
- **Places:** a pond in a park, an old open garage with a workbench, a playground with a sand pit and swings, a row of torn-down houses with broken foundations and a heap of dead TVs, and a block of plots for sale (Architecture's plots, from the Root Directory). Some yards have a blocky legacy tree; some lots have gone wild.
- **Haze:** it thickens as you go out over the island, so you see about 250 to 450 tiles. Rays stop where nothing can be seen any more.

### Active area (the chunk loader)

What's **drawn** is decided by the rays alone: they only cross what's in view, and nothing past the haze. The chunk loader decides what **runs**:

- The world is cut into chunks of 64 x 64 tiles.
- **Settings > Display > Active area** picks how many chunks round you run their physics and workings: 1 to 8 each way. The default is **4** (256 tiles each way). Past that, a working thing is only a few pixels even at the finest detail, and the island's haze fades things out about there.
- Further out, things keep their last state: still drawn, standing still. Their timers go by the clock, so when you come back they catch up at once.
- Today it runs the doors. Gathering spots, respawns and mobs will join it as they arrive, which is when a bigger area starts to cost more processor time. On a weaker PC, 2 or 3 is plenty.
- F9 shows the area and how many chunks are running.

### How heavy it is

Timed on the software card at 480 x 270 cells (lower is better):

| View | Card | Processor |
|---|---|---|
| Port 80: your door across the court | 154 ms | 211 ms |
| Port 80: along the ring | 124 ms | 221 ms |
| Neighbourhood: down the avenue | 90 ms | 159 ms |
| Neighbourhood: along a street of houses | 79 ms | 100 ms |
| Neighbourhood: over the rooftops | 80 ms | 148 ms |
| Neighbourhood: from its edge into the haze | 55 ms | 97 ms |

The land and the houses are built from tiles, which the rays cross cheaply. The scenery pieces are plain: boxes, posts, roofs and blocky trees, with no dense foliage. The safety guard stays on as always.

## Watch Daemons, the Lurker, and mobs in their own places (new in v0.0.175)

- **Watch Daemons guard the strip mall.** Four lean night watchmen with lanterns hover over the car park. A mob that comes onto the mall's ground and they fly out and burn it down with lantern beams, then go back to their posts. A mob a Watch Daemon has hit gives **no XP, no Execution credit and no loot**, so they can't be used to farm.
- **A new mob, the Lurker:** the shadow of a person walking the street, phone glow in hand, each one a different shape (long coat, hoodie, tied-back hair, cap, shoulder bag). When it sees you it freezes (**SEEN**), then comes for you: **Lunge** (move), **Read Receipt**, **Doomscroll** and **Long Reach**.
- **The Deepfake wears a borrowed face:** it looks like another mob or a person walking by and is harmless until you come close, then the mask tears away and it fights with its own attacks (**Face Peel**, **Masks**, **Glitch Slices**). It no longer copies you.
- **Mobs in their own places** (never near the mall):

| Mob | Where it turns up |
|---|---|
| Ransomware Lock | by front doors |
| Faded Memory | in back yards |
| Web Crawler | up on roofs (it drops down once it's after you) |
| Trojan Gift | looking just like a loot box under its beam |
| Phishing Hook | where something died, or where a drop might be |
| Tracking Cookie | only while your Stealth is above base |
| Lurker and the rest | walking the streets, and in the danger spots' packs |

- **Skill in peace:** while you gather, craft, crack a lock or build, mobs leave you be; once you stop they can notice you again.
- **The leash:** a mob follows you only so far (60 tiles) from where it came out, then gives up, goes home and heals.

## Mobs fight in the air: a move and signature attacks each (new in v0.0.174)

- **Air combat.** Most mobs now fly with you and keep up; the Antivirus Patrol, Captcha Warden, Web Crawler and the Botnet hub hold the ground and fire up at you.
- **A move each**, to keep up or cut you off; where it lands is marked with a ring:

| Mob | Move | Signature attacks |
|---|---|---|
| Faded Memory | Blink Ahead | Deja Vu, Photo Flash, Forget-Me-Not |
| Antivirus Patrol | Jump Jets | Scan Sweep, Quarantine Lance, Definition Flak |
| Web Crawler | Web Swing | Web Net, Link Reel, Spiderlings |
| Spambot | Pop-Up | Pop-Up Wall, Spam Burst, Chain Mail |
| Tracking Cookie | Afterburner | Crumb Trail, Third Party, Ram |
| Phishing Hook | Reel Zip | Cast, Bait Shower, Net Drop |
| Botnet hub | Reroute | Ping Flood, DDoS (every node joins in) |
| Botnet node | Swarm | Formation Ring, DDoS |
| Packet Worm | Dive | Eruption, Packet Stream, Retransmit |
| Trojan Gift | Gift Drop | Surprise Package, Ribbon Lash, Horse Charge |
| Ransomware Lock | Lockstep | Lockdown, Encryption Ring, Countdown |
| Captcha Warden | Refresh | Select All Squares, Distorted Text, Checkbox |
| Deepfake | Recast | Face Peel, Masks, Glitch Slices |
| Null Pointer | Dereference | Void Well, Segfault, Dangling Pointers |
| Lurker | Lunge | Read Receipt, Doomscroll, Long Reach |

- **The rules every attack keeps:** a wind-up you can see, no homing, real shots you can dodge or dash through, and a gap in every wall or shell. A shot that flickers isn't armed yet.
- **Shots you can read:** each looks like what it is and glows with a bright tail.
- **Pulled and reeled:** a Void Well drags you while it's open; a hook or link-thread reels you in only if it hits you.
- **Solid looks:** every mob rebuilt from solid pieces with fitting words, its own poses and its own way of breaking apart.

## The Neighbourhood finished: 13 new mobs, Execution and open stores (new in v0.0.173)

- **13 new mobs.** The Neighbourhood isn't really a neighbourhood: it's your mind dressing up a digital space as something it can bear to look at, so its mobs are internet beings in that disguise. **Faded Memory** blinks round you and casts. **Antivirus Patrol** fires long shots from range. **Web Crawler** reels you in on a link-thread. **Spambot** sprays walls of ad panels. **Tracking Cookie** latches on, and while it's on you every mob sees through your Stealth. **Phishing Hook** looks like a loot beam until you come close. **Botnet** nodes hang round a hub: destroy the hub and they all fall. **Packet Worm** dives underground (hard to hurt there) and copies itself when badly hurt. **Trojan Gift** unpacks into a brute. **Ransomware Lock** chains one of your hotbar slots for a few seconds. **Captcha Warden** shrugs off most damage except while a tile is lit. **Deepfake** mirrors your moves. **Null Pointer** drags you in and hits hard up close. The old drones, brutes, turrets and daemons are gone.
- **The zone's pool.** Each spawn picks its kind from the zone's pool, then rolls its rarity and modifiers. Every kind can turn up at any danger spot, but each spot leans to a few that suit it. Packs are mixed.
- **8 new modifiers (15 in all):** Leeching, Teleporting, Splitting, Chilling, Reflecting, Hasted, Summoner and Corrupting.
- **Execution.** The SysAdmin Terminal gives kill tasks (destroy 10 or more of one kind: Execution XP per kill, then bonus XP and points) and posts bounties on named Rares and a Legendary (Execution 5). A taken bounty comes out with its spot's pack, marked WANTED. Points buy orbs.
- **Stores open.** The Toolkit, the Data Dump and the Energy Exchange sell for Bits and buy what fits their trade (the Toolkit takes almost any junk), in every town.
- **The Darknet Broker.** Crack its hatch once with a bypass probe (Hacking 5); after that it sells bypass probes and the stealth outfit, and fences gear.

## Hacking: see how far the lock turns (new in v0.0.172)

- From testing: the dial now shows where the lock must turn to. A bright **OPEN** mark sits at the end of a track round the lock's ring, and the track lights up (green to gold) as the ring turns, with how far it has turned in **percent** in the middle. If it sticks part way, you can see how close the probe was.

## Building, the rooftop run and crafting, from testing (new in v0.0.171)

- **Wooden wall panels:** walls, doorways and windows are now thin wooden board panels that go along a tile's **edge**, so floor tiles with walls round them make a real room. Build mode snaps a wall to the edge of the tile you look at that's nearest your aim. Old thick walls in a saved plot come back to you as parts.
- **Doorway fixed:** a doorway's lintel used to make the floor under it count as too high a step, so you couldn't walk in. Now you walk straight through (and doorways are wider and taller).
- **Roofs:** Flat roof, plus **Roof slope** (Architecture 3: 2 planks, 2 pins; **R** turns it), **Roof ridge** (4: 3 planks, 2 pins) and **Roof peak** (5: 3 planks, 3 pins). Slopes in a row climb, so slopes up from the front and back that meet a ridge make a pitched roof of any size.
- **A second storey:** **Stairs** (Architecture 4: 6 planks, 6 pins) take two tiles up to the next storey. Build floors, walls and furniture upstairs and roofs on top. You build on the storey you stand on (or fly at).
- **A ghost of the piece:** build mode draws the picked piece itself in glowing lines where it will go, green if it fits and red if not, with an arrow for the way it faces.
- **Furniture on half tiles:** furniture snaps to half-tile spots: a chair takes a quarter of a tile, a bookshelf a tile wide and half deep, a workbench a tile by half.
- **Lighter build mode:** your plot used to hold every piece you could build, made ahead and hidden (about 5,000 pieces the graphics card still checked). Now only what you've built is there. The panel is a slim bar: piece, cost, storey, Architecture level and keys. Keys: **1** floor, **2** wall/doorway/window (press again for the next), **3** stairs, **4** roofs (again for the next), **5 to 0** crate, chair, bookshelf, cable lamp, workbench, storage cache; or the mouse wheel.
- **Zipline home:** the rooftop run's last obstacle is a zipline: climb the mast on the last roof and ride the cable over the roofs to a tower beside the drainpipe, back at the start.
- **Crafting screen:** more room between bars and buttons; each action is framed in the colour of the bar it works on, with an icon (progress, quality, both, repair, CP, buffs) and a key to the colours.
- **What you have:** the crafting menus show, for every part, how many you have in your bag and Resource Bag, green when there's enough and red when not. Crafting takes parts straight from the Resource Bag, which holds every gathered resource.
- **Firmer grips:** the data-pick, code-hatchet and sniffer rod are held in a full fist (the rod with the wrist bent forward and the thumb on top); the packet-net hand sits further onto the screen.

## Mobs (new in v0.0.170)

- **What they are:** rogue AI built of glowing wireframe and code glyphs. **Swarm Drones** fly at you fast in numbers (melee). **Null Brutes** are slow and heavy with glyph-plated fists, lunges and leaps (melee). **Sentry Turrets** stand on tripods and fill the air with ranged bullet-hell patterns. **Script Daemons** hover, fire magic rings, spirals and walls, and teleport round you. They use everything the training dummies learned: Stealth sight, dodging, overheat, the lot.
- **Where:** four **danger spots** in the Neighbourhood, away from the strip mall so the town stays safe: **The back lots** (level 2), **Dead-end commons** (level 4), **Torn-down houses** (level 6) and **Behind the old garage** (level 9). Each is on the area travel map. A pack comes out when you come within about 150 tiles; once you wipe it out, a new one comes a minute later. Mobs never leave their spot.
- **Rarity:** packs are rolled. **Common** packs of 6 to 9 mixed mobs (no aura); **Magic** packs of 4 or 5 of one kind with a **blue aura**, sharing one modifier; **Rare** mobs (1 to 3, with commons) with a **yellow aura**, 2 to 4 modifiers and a random name; and now and then a **Legendary** with an **orange-brown aura** and rising sparks, 4 or 5 modifiers. Rarer mobs have much more life (2.5x, 4.9x, 8x), hit harder and move faster. **Uniques** (red) are hand-placed boss mobs and come later.
- **Modifiers:** Hardened (60% more life), Overclocked (25% faster), Brutal (40% harder hits), Shielded (a shield of 40% of its life soaks hits first and comes back 4 seconds after its last hit: the cyan line on its bar), Regenerating (2% of its life a second; Corrupt stops it), Volatile (bursts into a shockwave along the ground when it dies: jump it) and Frenzied (50% harder hits and 20% faster below half life). Magic and better mobs show their name over the health bar; rares also show their kind and modifiers.
- **XP:** hits give combat XP as before (4 per damage to your style, a third to Bandwidth). A kill adds a **kill bonus** that grows with rarity and with each modifier, to the style that landed the kill, and a third as much to Bandwidth.
- **Loot boxes:** the first mob you kill drops a **loot box** with a **beam of light**: white, blue (blue gear or orbs), yellow (yellow gear or the better orbs) or orange-brown (a Legendary fell into it). Anything that dies within 12 tiles adds its loot to the same box. Walk up and press **Interact** to open it, then click a line (or press **1 to 9**) to take it, or **Take all** (**Space**). Bits always fit; gear and orbs need room in your bag. An emptied box vanishes. Boxes aren't saved when you quit.
- **What drops:** Bits from everything (more from rarer mobs and higher levels), gear of the zone's tier (Copper below level 6, Silicon from 6) as white, blue or yellow pieces, and orbs (the better ones, like Build, Recompile and Inject, only from rare and better). Free test orbs are still given while testing.

## Architecture: your plot and build mode (new in v0.0.169)

- **Your plot:** interact with the **Root Directory** at the strip mall and it gives you a 12 by 12 tile plot on a Neighbourhood street (free while testing). It shows on the area travel map as **Your plot**. A **sawbench** stands at its front corner.
- **Planks:** at the sawbench, one log makes 2 planks (Architecture 1) and a Root Directory log makes 5 (Architecture 10). Building also uses copper pins, glass, cable thread and copper ingots.
- **Build mode:** on your plot press **B** (a key you can change). A glowing outline snaps to the tile you look at: **green** if the picked piece fits there, **red** if it can't (with the reason when you click). **Click** to place (its parts are used), **right-click** to take back the top piece on that tile (furniture, then the wall, then the roof, then the floor; the parts come back). Pick pieces with the **mouse wheel** or **1 to 0** and **-**; **R** turns chairs, bookshelves and workbenches. **B** or **Esc** leaves; walking off the plot leaves too.
- **Pieces (level, parts):** Floor (1: 1 plank), Wall (1: 2 planks, 2 pins), Doorway (2: 2 planks, 3 pins), Window (3: 2 planks, 1 glass), Roof tile (3: 2 planks, 2 pins), Crate (1), Chair (2), Bookshelf (5), Cable lamp (6: 2 cable thread, 1 glass, 2 pins), Workbench (8: also 1 ingot) and Storage cache (10: also 2 ingots).
- **Using furniture:** the **workbench** works as a hobby bench and the **storage cache** opens your bank.
- **XP:** each piece pays Architecture XP (6 to 80) the first time you have that many of it on your plot, so taking back and placing again doesn't pay twice.
- Your plot is kept in your save.

## Hacking: smart locks and doorbell cams (new in v0.0.168)

- **Where:** most front doors in the Neighbourhood have a **smart lock** (a small keypad by the handle, Hacking 1) and some have a **doorbell cam** beside the door (Hacking 5). Stand on the porch facing the door and interact.
- **Probe and dial:** move the **bypass probe** round the half dial (mouse, or A and D, or the arrow keys), then hold **W** or **Space** to turn the lock. Within the hidden sweet spot the lock turns all the way and opens. Further off it turns only part way and sticks; keep holding and the probe **strains** (the red bar) until it **snaps** (one probe used). Let go, move the probe, try again. The sweet spot is wider at higher Hacking levels (locks 8 degrees each side plus 0.4 per level, cams 5 plus 0.3), and the ring turns part way within about 40 degrees of it, which tells you you're close.
- **Brute force:** press **B** (or the button): a straight chance (locks 45% plus 3% per level, cams 25% plus 3%, at most 90%). It always uses a probe. If it fails, the **alarm trips** and that lock or cam is locked down for a minute.
- **Rewards:** a lock pays 5 to 13 Bits plus half your level and 15 Hacking XP; a cam 15 to 30 Bits plus your level and 35 XP. Brute force pays half the XP. A cracked lock stays open (can't be cracked again) for five minutes.
- **Bypass probes:** made at the anvil (Compiling 2): 5 from a copper ingot and 2 copper pins. Every save gets **20 free** while testing.
- **Relaxed skilling** brute forces for you instead of the dial.

## The rooftop run (new in v0.0.167)

- **The rooftop run (Routing):** obstacle laps over a row of six houses side by side in the Neighbourhood, marked "Rooftop run" on the area travel map. Seven obstacles in order: **Climb the drainpipe** at the first house's end wall (start at the glowing pad on the lawn), then along each roof's glowing catwalk to a **Balance the cable** or a **Packet jump** pad (they take turns) across to the next roof, and **Slide down the gutter** at the far end. Interact at an obstacle's start and you're carried across it.
- **XP:** drainpipe and gutter 8 Routing XP each, cables and jumps 14, and a full lap in order (drainpipe first, gutter last) 40 more, about 120 XP a lap.
- **Slipping:** below Routing 11 a cable or jump can make you slip off halfway and fall (20% at level 1, 2% less each level). A slip breaks the lap.
- Coming next: Hacking (smart locks and doorbell cams on the houses, which you can already see on many front doors), then Architecture.

## Tester fixes: whole shop fronts and vines (new in v0.0.166)

- **Shop fronts:** every store and counter in the Neighbourhood's strip mall and in Port 80 can now be used from anywhere along its front, end to end (before, only from near its middle). Kernel Cache's front is shared by its two counters: blades on the left, armour on the right. The area stays invisible, as before.
- **Cable vines:** a cable vine can be cut from anywhere along its fence, not just its middle stretch.

## Merging, the Resource Bag and loot graves (new in v0.0.165)

- **Merging (+1 to +9):** three copies of a piece (the same base at the same + level) merge into one a level up: 3 make a +1, three +1s make a +2, up to +9 (3 to the 9th power = 19,683 white bases for a +9). Right-click the piece you want to keep in your bag and pick **Merge 3 into +N**. It keeps its own rolled stats, rarity and quality; the two plainest copies (white first, then fewest stats, then lowest quality) are used up. Each + raises all its stats (base, built-in and rolled) by 10%, so +90% at +9. The + shows after its name.
- **Resource Bag:** a new **Resources** tab in your bag, after Items. Every gathered material and crafted part (ore, ingots, cable, sand, parts) goes in it, stacks with no limit and takes no bag slots. Depositing your bag at a Repository empties it too. Free from the start for now.
- **Loot grave:** crash on normal or hard with anything in the Resource Bag and it all falls into a **loot grave** where you went down (easy crashes keep it). It shows on that area's travel map as "Your loot grave": click the name to travel straight to it, then interact with it to take everything back. It stays until you collect it, but a new crash replaces it (the old one is gone).
- **Tester fixes:** the message after using an orb no longer covers the gear's stats (it's small, on a dark strip above the keys line); the code knife no longer makes you stand still while whittling.

## The crafting game, crafting tools and gathering abilities (new in v0.0.164)

- **The crafting game:** every recipe is now made in a few turns. Bars: **Progress** (fill it to make the thing), **Quality**, **Durability** (each action wears it; at 0 the craft breaks and the parts are lost) and **CP** (crafting points that abilities cost). Each turn has a condition: Normal, Hot (quality x1.5), Blazing (x2.5, then Cold) or Cold (x0.5). Quality actions build **Flow** (+10% quality each, up to 10). Number keys or clicks use abilities; **Auto** plays the rest plainly; **Give up** (Esc) loses the parts unless you haven't acted yet. Make 5 / Make all play one craft after another.
- **Quality:** on gear, each 5% quality adds 1% to its base and built-in stats (up to +20% at 100%). It shows on the piece, saves with it, and orbs keep it. Rarity still comes only from orbs. On anything else, quality gives up to +50% XP.
- **Crafting abilities (shared, by level):** Compile 1, Polish 1, Rush Build 2 (250% progress, works half the time), Patch Up 3 (+30 durability), Seize the Spark 4 (+20 CP when Hot or Blazing), Focus 5 (half durability wear for 4 turns), Overdrive 6 (+50% progress for 4 turns), Inspire 7 (+50% quality for 4 turns), Final Pass 9 (quality + 20% per Flow stack, spends Flow). **One per skill:** Hammer Down (Compiling 3), Precision Etch (Data Forging 4), Tight Weave (Thread Weaving 4), Slow Roast (Synthesizing 4), Salt the Key (Encryption 4).
- **Your crafting numbers:** Craftsmanship (progress per action) and Control (quality per action) = 10 + 2 per level; CP = 60 + 4 per level. Gear adds to them.
- **New crafting stats (tier 1):** Craftsmanship +2 to +6, Control +2 to +6, CP +5 to +15, crafting XP 3 to 8%, crafting durability +5 to +10, +1 to +3 unseen levels in one crafting skill. They roll on the new crafting tools and on the skilling outfit.
- **Crafting tools (off-hand):** Copper Build-Hammer (anvil, Compiling 3), Grill-Tongs (anvil, Compiling 4), Etch-Stylus (bench, Data Forging 3), Cipher-Key (bench, Data Forging 4), Weave-Hook (bench, Thread Weaving 3). Each has +1 level in its own skill built in.
- **Gathering abilities:** while gathering, keys 1 to 4: Slow Ring (level 3: the ring closes at half speed for 20 s, ready again after 45 s), Wide Ring (6: twice the window for 20 s, 60 s), Sure Grip (9: the next 3 tries are sure, 90 s), Call the Ring (12: a ring opens now, 60 s). Levels count in the skill you're gathering with. **Milestones:** every 5 levels in a gathering skill, 2% faster tries; every 10, a 3% double-haul chance.
- **Relaxed skilling** (Settings, off by default): no crafting game and no gathering rings. Crafts are played for you plainly on the clock (ordinary quality), for relaxed or AFK play.

## Stealth, gathering tools and the skilling outfit (new in v0.0.163)

- **Stealth:** enemies (the dummies for now) must notice you. Each sees you up to 16 tiles off inside a cone in front of it (60 degrees each side), but only 3 tiles off behind or to the side. Until it notices you it goes about its business (wanders, stands or patrols; it doesn't hunt or shoot). A hit on one that hasn't noticed you does **x2** and shows **Stealth x2** over the damage number; the hit alerts every dummy within 6 tiles. Once a dummy has noticed you it forgets you only after 6 s more than 36 tiles away.
- **Stealth stat:** each % shrinks how far they see you (down to 40% of their sight at most). Tier 1 rolls 5 to 12%. It rolls rarely on head, body, legs, boots and gloves, and often on the skilling outfit and tools.
- **Gathering tools (gear):** Copper Data-Pick (Compiling 1), Code-Hatchet (1), Packet-Net (2), Sniffer Rod (5), made at the anvil from copper ingots, a legacy shaft (and cable thread for the net and rod). Held in the **off-hand**, each counts as that bag tool. Built in: +1 level in its skill while gathering. Rolls: gathering speed, double haul chance, gathering XP, unseen levels in a gathering skill (its own most often), Stealth.
- **Skilling outfit:** Copper Field Cap, Jacket, Trousers, Boots, Gloves, woven at the hobby bench (Thread Weaving 5 to 6) from cable thread with pins (the boots take an ingot). No combat stats; each has 3% Stealth built in and rolls Stealth (most often) and the gathering stats. Save it as a loadout to swap to.
- **New gathering stats (tier 1):** gathering speed 4 to 10%, double haul 3 to 8%, gathering XP 3 to 8%, +1 to +3 Data Mining / Code Harvesting / Packet Sniffing levels (they help the odds, not what a spot needs).
- Stalls don't sell the tools or outfit: they're crafted, then rolled with orbs like any gear.

## Tester fixes and Encyclopedia search (new in v0.0.162)

- **Roofs:** some houses' lots started half a tile off, so their roofs sat half a tile off the walls (an open strip on one side, too much overhang on the other). Lots now start on whole tiles; every roof fits.
- **Shoals:** 32 shoals now (16 ping, 8 spam, 8 burst), in the gutters of the north-south and the east-west streets. Each packet is drawn as a block of cells about its real size, and never smaller than about 18 pixels across, brighter, so shoals stay visible at small cell sizes.
- **Gathering animations:** the pick and hatchet swing with the arm (the fist rises up and back, then drives down and out); the net sweeps and the rod flicks with the wrist, the hand turning with the tool's handle.
- **Encyclopedia search:** a framed, labelled search box ("click here and type"), a blinking cursor while typing, and keywords on every entry (shown under it): section words (gear, armour, recipe, fishing...) and other names players use (energy shield = Buffer, hp = Bandwidth, mining = Data Mining, woodcutting = Code Harvesting, fishing = Packet Sniffing).

## Encyclopedia (new in v0.0.161)

- **Where:** a new **ENCYCLOPEDIA** tab in the bag (I or Tab, then Q/E), and an **Encyclopedia** button on the main menu and the pause menu.
- **What's in it:** everything in the game today, all shown from the start: materials, crafted parts, items and tools, gear, orbs, gear stats, skills, abilities, spell parts, crafting stations, places and terms. Each entry says what it is and how to get it (green lines: where to gather it, which station and skill level makes it, which stall gives it).
- **Search:** just start typing. Every word you type must be found, in any order ("spell suppression", "treads mesh"). Names that match come first, then entries that mention the words.
- **Keys:** Left/Right pick a section, Up/Down (or the mouse wheel) pick an entry, Page Up/Down jump, Esc stops typing, then clears the search, then closes. Click a section or an entry to pick it.
- **Small windows:** the bag's tab names shorten (ITEMS, SKILLS, ABILS, GEAR, SETS, SPELLS, ENCYC) when the full names won't fit.

## New defences, stat tiers, slot odds and tagged orbs (new in v0.0.160)

- **Five new defensive stats:**
  - **Block:** a chance to stop a melee or ranged hit whole (at most 75%). Tier 1 rolls 2 to 5%. Rolls on body armour, legs, gloves and weapons, mostly on melee gear.
  - **Spell suppression:** a chance to take half from a magic hit. Tier 1 rolls 4 to 9%. Rolls on body armour, legs, boots, gloves and helms, mostly on magic gear.
  - **All resistances:** adds to Cryo, Arc and Thermal at once. Tier 1 rolls 3 to 6%.
  - **Maximum resistance:** raises the 75% cap (up to 90%). Tier 1 rolls +1%. Rare.
  - **Faster Buffer recharge:** the Buffer starts refilling sooner and refills faster. Tier 1 rolls 10 to 20%.
- **Stat tiers.** Every rolled stat lands in one of three tiers inside its range: T3 (the low third, 6 in 10), T2 (3 in 10) and T1 (the top third, 1 in 10). The tier shows after each stat on the piece. Later gear tiers (Silicon and up) still roll bigger numbers.
- **Each slot has its own odds.** Boots favour movement speed, dodges and dashes; gloves attack, fire and cast speed, crit and leech; body armour Defence, Buffer and max Bandwidth; helms Bandwidth, regen, lock-on and cooldowns; legs dodges; weapons power, crit and speed. All resistances and maximum resistance are rare everywhere. Style leaning stays as in v0.0.159.
- **Stats for one piece.** Armour can roll "more Defence on this piece" and weapons "more Power on this weapon" (tier 1: 10 to 30%). They multiply that piece's own Defence or Power only.
- **Four tagged orbs**, made at the hobby bench: **Harden** (adds a defence stat), **Exploit** (an attack stat), **Macro** (a caster stat) and **Spectrum** (a resistance or other elemental stat), each to a blue or yellow piece with room. Harden, Exploit and Macro need Data Forging 3, Spectrum 6. Every save gets 20 of each to test, once.

## More stats, style odds, crafting yards and new Defences (new in v0.0.159)

- **Ten more stats** gear can roll:
  - **Fire rate** (ranged weapons fire again sooner; a wand uses cast speed) and **melee reach** (slashes and jabs reach further).
  - **Faster lock-on** and **extra lock-on targets** (not on the Vector Gauntlet, which always locks one).
  - **Faster shots and spells**, **bigger spell area** (rings and splashes), and a **chance for a spell to cost no script-chips**.
  - **Leech** (a share of the damage you deal comes back as Bandwidth), **thorns** (a melee attacker close by takes damage back) and a **chance to stun** what you hit.
  - **Attack speed is now melee attack speed.** A ranged weapon you already had with attack speed now has fire rate instead. Mesh gloves' built-in stat is fire rate.
- **Stats keep to their style.** Gear built for one style (a weapon, or Chassis, Mesh or Vestments armour) rolls another style's stats about 20 times less often. Weapons can now roll any style's power and speed, so a hybrid piece is possible but rare. Stats every style uses, and the Defences, roll as often anywhere.
- **Your three Defences work differently** (numbers to be tuned later):
  - **Melee Defence is Armour.** It takes Armour / (Armour + 25 x the hit) off a melee hit, at most 75%: it stops small hits much better than big ones.
  - **Ranged Defence is Evasion.** Each point is a 0.5% chance (at most 75%) to dodge a ranged hit whole. The chance is counted up from hit to hit, so with 50% exactly every other hit misses: no long runs of bad luck.
  - **Magic Defence is Warding.** Each point adds 1 to your Buffer shield.
  - Below zero, each Defence still adds damage as before. Enemies' Defences are unchanged. The Equipment tab's total row shows what each of yours does.
- **Crafting yards by the banks.** Port 80 and the Neighbourhood's mall each have a crafting yard by The Repository: a smelter, an anvil, a hobby bench, a grill and a transformer box in a row on a lit wireframe floor. In Port 80 it's on the bank's high ledge, past its door; at the mall, out on the car park in front of the bank's branch.

## More gear stats, prefixes and suffixes, boots and gloves (new in v0.0.158)

- **Prefixes and suffixes.** Every rolled stat is a prefix (Melee, Ranged or Magic power or defence, max Bandwidth, Buffer, movement speed) or a suffix (everything else).
  - **Blue** holds up to 1 prefix and 1 suffix and wears their names: *Overclocked Copper Data-Blade of Caching*.
  - **Yellow** holds up to 3 prefixes and 3 suffixes, rolls with 4 to 6, and gets a random name (*Vector Fang*); its base shows under the name.
  - **Orange** is for uniques: fixed stats and their own names. None exist yet; they'll come with enemies.
- **Ten new stats:** Buffer, longer dodges, longer dodge invincibility, Cryo, Arc and Thermal resistance (at most 75% each). Luck, more drops, better drops and Alarm (more enemies) are planned for when enemies arrive.
- **Each slot rolls its own stats.** Only boots roll movement speed; gloves carry attack speed, cast speed and crit; body armour, dodge invincibility; legs, longer dodges and dash speed; helms, Bandwidth, regen and cooldowns. Copper gear (levels 1 to 10) is tier 1; later tiers roll bigger numbers.
- **Buffer** is a cyan shield bar over your Bandwidth bar. Hits take it down first; it refills quickly once you go 3 seconds without being hit.
- **Built-in stats.** Each kind of base has one fixed stat, shown above its rolled ones: boots +move speed, gloves +attack (or, for Logic Robes, cast) speed, rings and body armour +Buffer, helms and hoods +max Bandwidth, legs +longer dodges, blades, needles and packet gauntlets +crit, mauls and vector gauntlets +Overclock Gauge, wands and cores +cast speed.
- **Boots and gloves**, Copper and Silicon, in all three armour styles (Chassis Boots and Grips, Mesh Treads and Gloves, Vestments Slippers and Wraps), made at the anvil (Compiling 2 for Copper, 10 for Silicon) and in the Armour stall.
- **Elemental bolts.** Magic dummies' bolts are now Cryo (pale blue), Arc (white-orange) or Thermal (fiery), so resistances do something you can test.
- **The orbs follow the new rules.** Append (blue) and Inject (yellow) add a stat only where its side has room. Upgrade keeps a blue's stats and adds one. Build and Recompile roll 4 to 6. Purge keeps the piece's colour. Uniques can only be Rebalanced.
- **Your gear carries over:** a piece from v0.0.157 with 1 or 2 stats is blue; with 3 or more it's yellow and keeps all of them (even 7).

## Crafting, gear with rolled stats and orbs (new in v0.0.157)

- **Crafting stations in the Neighbourhood**, built as glowing wireframe: a smelter and an anvil in the old garage, hobby benches in open back rooms behind some houses, kettle grills in some back yards, and transformer boxes on some street poles. Walk up and press Interact to open the station's list.
- **Pick a recipe** (wheel or arrows), then **Make 1, Make 5 or Make all** (Enter makes all). You make one every 1.8 seconds, with XP for each, until you walk away, run out of parts or fill your bag.
- **What each makes:** the smelter, copper ingots (copper hex-ore + solder flux) and silicon ingots (Compiling 10); the anvil, copper pins and white Copper gear (Compiling 1 to 5) and white Silicon gear (Compiling 10); the hobby bench, glass, lenses, blank chips and Copper and Silver Rings (Data Forging); the grills, energy cells from packets and a log (Synthesizing); the transformer box, script-chips from static shards and blank chips (Encryption).
- **The code-knife** works anywhere: use it from your bag (Enter, or right-click > Use) for legacy and Root shafts, cable thread and copper packets (Thread Weaving).
- **Gear with rolled stats.** On top of its own stats, gear can roll extra ones: Melee, Ranged or Magic power or defence, max Bandwidth, faster Bandwidth regen, a chance to crit (hits for 1.5x), faster attacks, faster casting, faster cooldowns, faster movement, faster dashes, more Overclock Gauge. Weapons roll from a smaller set that suits them.
- **Rarity by how many it has:** white 0, blue 1 or 2, yellow 3 or 4, orange 5 to 7. The name, its rarity line and its stats show in the piece's colour; a rolled piece has a small coloured corner in the bag. Everything crafted, and all gear you already had, is a white base.
- **Ten orbs change the rolls.** Right-click a piece in your bag: the orbs that fit it are listed.
  - Patch: white to blue (1 or 2 stats). Hotfix: reroll a blue's stats. Append: add a stat to a blue with one.
  - Upgrade: blue to yellow. Build: white to yellow (3 or 4 stats). Recompile: reroll a yellow or orange.
  - Inject: add a stat to a yellow or orange (a yellow with 4 becomes orange). Purge: remove one stat at random. Wipe: back to white. Rebalance: reroll the numbers, keeping which stats it has.
- **Free while testing:** every save, new or old, gets 20 of each orb and a code-knife, once. Later, orbs will only drop from enemies.
- Saves keep your orbs, crafted things and rolled gear (worn, in the bag, in the bank and in loadouts). Older saves load as before.

## Tester fixes: the bank's pointer, four hand moves, travel map names (new in v0.0.156)

- **Fixed: no mouse pointer at The Repository.** The bank's screen now frees and shows the pointer, as every other screen you click on does.
- **Emergency Buffer:** the palm comes up towards you with the green sphere in front of it (Load Balancer's look), instead of the back of the hand closing into a fist.
- **Hot Swap:** the forearm comes down level with the floor and the wrist stays straight as the hand takes hold of the weapon wrist.
- **Kernel Smash:** the wrist stays straight and the elbow drops below it, so the fist rises with the forearm standing up under it.
- **Kinetic Slam:** rises the same way (straight wrist, elbow under the fist) before it drives down.
- **The area travel map's names stack.** Names that would run into each other now sit above or below one another (or beside, if there's no room), and none go behind the side panel, so every one can be read and clicked. The nearest names keep their places.

## Gathering in the Neighbourhood (new in v0.0.155)

- **Walk up to something you can gather and press Interact.** The prompt says what you'll do and the level it needs. Your character swings the tool on a steady rhythm until something comes out, then keeps going until the spot runs out, your bag is full, or you walk away or press Interact again.
- Each catch gives you the item and XP. Level 1 to 10 takes about 15 minutes of steady work in each skill.
- **Data Mining** (the data-pick):
  - Copper-veined rubble on the torn-down lots: copper hex-ore or solder flux (level 1).
  - The playground's sand pit: silica (level 5). The heap of dead TVs: static shards (level 5).
  - Pale blue-white silicon crystal, on some of the lots: silicon hex-ore (level 10).
- **Code Harvesting** (the code-hatchet):
  - Legacy trees in the yards: legacy logs (level 1).
  - Cable vines wound up back fences and the old garage's back wall: raw cable (level 5).
  - Root Directory trees on the plots for sale, taller with dark bark and glowing folder-tree roots: Root Directory logs (level 10).
- **Packet Sniffing:**
  - Shoals of packets dart in the street gutters, and move along the gutter every minute or so.
  - The packet-net catches ping packets (level 1) and burst packets (level 10). The sniffer rod with cookie bait catches spam (level 5); each catch uses one bait.
- **The ring:** every few swings a ring closes in on the spot. Press **Use** as it meets the inner circle to get double for that catch. Missing it costs nothing.
- **Spots run out and come back.** A spot gives a few catches, then turns into a grey wireframe and comes back on its own after a while. Shoals never run out.
- **A free gathering kit:** every save, new or old, gets a data-pick, a code-hatchet, a packet-net, a sniffer rod and 50 cookie bait in the bag, once. Free while testing.
- **Sounds:** soft synth clicks for each swing (a tick for the pick, a thunk for the hatchet, a swish for the net), a chime when you hit the ring and a low blip when a spot runs out.
- **How heavy it is:** the spots are a few simple shapes each. Timed on the software card at 480 x 270 cells, the Neighbourhood's views take 30 to 47 ms on the card and 66 to 98 ms on the processor, still lighter than Port 80's busiest view (55 ms and 152 ms).

## A 28-slot bag, the bank, and the Neighbourhood's strip mall (new in v0.0.154)

- **The bag has 28 slots.** Open the inventory and the Items tab lays out what you carry in 4 x 7 slots.
  - **Food stacks:** apples, energy cells and script-chips each take one slot however many you have. Everything else (flowers, gear, the lantern) takes one slot each. Bits stay a counter.
  - **Drag** a slot onto another to swap them; your arrangement is kept and saved.
  - When the bag is full, it says so and nothing more goes in.
- **Right-click anything in the bag** for a small menu next to it: Eat, Light, Plug in or Equip where they fit, then **Drop** (a whole stack), **Drop 1** (one from a stack), **Drop all** (every one of that kind), **Examine** and Cancel.
  - **Dropped things are gone for good** for now: there are no items on the floor yet.
- **The bank: The Repository.** Use it in Port 80, or at its Neighbourhood branch.
  - A dark steel vault trimmed in gold. Your bank on the left, your bag on the right.
  - **Click** to withdraw or deposit; pick the amount with **1, 5, 10, All**. Right-click for every amount and more options. **Deposit bag** and **Deposit worn** empty your bag or what you wear in one go.
  - **Tabs:** drag something onto **+** to start a new tab (up to 9), or onto a tab to move it there. Name tabs, pick their icon, remove them (what's in them goes back to the main tab).
  - **Search** finds things by name.
  - **Placeholders:** switch them on and anything you take all of keeps its place, shown as a ghost, so it goes back to the same spot. Or right-click one thing and choose "Keep its place". Release a placeholder when you don't want it.
  - **Space:** 200 slots to start, bought 50 at a time up to 800. **Free while testing**, since there's nothing to earn Bits with yet.
- **Your saves carry over.** The bag and the bank are saved with everything else. If an older save carries more than fits in 28 slots, the rest goes straight to your bank and the game says so.
- **The strip mall** (the Neighbourhood's little town): a row of shopfronts on the arrival green along the cliff, with neon signs over lit windows, pavement and a car park with faded bays.
  - From west to east: The Toolkit, Script Kiddies, Kernel Cache, Packet Drop, **The Repository** (the bank's branch), Data Dump, Energy Exchange, SysAdmin Terminal and Root Directory. Down the alley at the east end there's a locked hatch.
  - Script Kiddies, Kernel Cache and Packet Drop open their counters as Port 80's do; the rest aren't open yet.
  - The mall is on the travel map's Roads and its stores have names you can click.
- **Fixed:** on the Neighbourhood's island, stores and doors couldn't be used, because the land itself counted as a wall between you and them.
- **How heavy it is:** the mall is plain tiles and a few boxes. Timed on the software card at 480 x 270 cells, the mall's views take 35 to 42 ms on the card and 67 to 74 ms on the processor, lighter than Port 80's busiest views.

## Free travel flies around things (new in v0.0.152)

A fix found in testing: on the area travel map, **Free** switched to following the Roads whenever something was in the way. Now it flies:

- **Straight** when the air is clear.
- **Around** what's in the way (cliffs, bridges, fire escapes, balconies) for nearby trips: a quick search through the air, then straightened.
- **Long trips** (round the ring canyon, through a passage into the court) take their general way from the town's layout, then fly straight through the air wherever it's clear and around anything left, instead of following the walkways.

The search is capped (a fraction of a second per click), so clicking never stalls the game or loads the computer.

