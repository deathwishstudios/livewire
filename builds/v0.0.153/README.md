# Livewire v0.0.153

The first of the level 1 to 10 zones: **the Neighbourhood**, straight out of Port 80's bottom-right way out, with no loading. Plus a new **Active area** setting.

## New in v0.0.153

### The Neighbourhood

- **Getting there:** fly or walk out of Port 80's **bottom-right way out**. The canyon opens straight onto it. The big cable comes down to a pylon on the green where you arrive. On the area travel map it's "The Neighbourhood".
- **The island:** about 600 tiles across, at street level, with Port 80's outer cliff towering along its north side. The other edges drop into the endless haze. Fall off, and when you come round you're back over its land.
- **Streets:** a grid of suburb blocks with pavements, dashed lines, street lamps, and a gutter of flowing light along every kerb.
- **Homes:** about 300 glitched real houses.
  - Pitched or hipped roofs, porches, chimneys, fences.
  - Faded colours, like old photographs.
  - Panels of wall that haven't rendered show as a glowing wireframe.
  - Some windows are lit.
- **Places:** a pond in a park, an old garage, a playground with a sand pit, torn-down houses and a heap of dead TVs, and a block of plots for sale. All are named on the area travel map, and its Roads run down every street.
- **Haze:** it thickens over the island, so you see about 250 to 450 tiles.

The ways to train each skill here come next, round by round: gathering, then crafting, then Architecture, Hacking and Routing.

### Active area (Settings > Display)

What's drawn is still only what's in view. This setting decides what **runs**: the world is cut into chunks of 64 x 64 tiles, and only the chunks this many each way round you run their physics and workings (1 to 8, default **4**). Further out, things wait where they are and catch up when you come back. Today that means the doors; gathering spots and mobs will follow. F9 shows it.

### Lighter than Port 80

Measured on a software graphics card, the Neighbourhood's views draw in 55 to 90 ms a frame, against 124 to 154 ms for Port 80's busiest views. The safety guard stays on as always.

## What to test

- Walk off the end of the walkways in the bottom-right way out onto the island, and fly over the rooftops. How does it look? How does it run at your usual detail with F9 open?
- Fall off an edge and check that you come back down over the island.
- Area travel map (V, then O): click the Neighbourhood's names, with Roads and Free.
- Settings > Display > Active area: try 1, 4 and 8. Nothing should look different yet.

## Files

- **[Livewire v0.0.153.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.153/Livewire%20v0.0.153.zip)**: the full game (Windows, Linux, macOS). It unzips into its own "Livewire v0.0.153" folder.
- **[Livewire v0.0.153.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.153/Livewire%20v0.0.153.exe)**: the Windows game on its own.

Bringing a save over: unzip beside your old version, then **Load Game → Transfer a save**.
