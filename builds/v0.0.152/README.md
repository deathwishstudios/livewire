# Livewire v0.0.152

Free travel on the area travel map now flies around whatever is in the way instead of switching to the Roads.

## New in v0.0.152

A fix found in testing: on the area travel map, **Free** switched to following the Roads whenever something was in the way. Now it flies:

- **Straight** when the air is clear.
- **Around** what's in the way (cliffs, bridges, fire escapes, balconies) for nearby trips: a quick search through the air, then straightened.
- **Long trips** (round the ring canyon, through a passage into the court) take their general way from the town's layout, then fly straight through the air wherever it's clear and around anything left, instead of following the walkways.

The search is capped (a fraction of a second per click), so clicking never stalls the game or loads the computer.

## What to test

- Area travel map (V, then O), Free: click places behind cliffs, inside the court from the ring, and past fire escapes and bridges. It should fly round, never through anything, and never follow the walkways when it doesn't need to.

## Files

- **[Livewire v0.0.152.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.152/Livewire%20v0.0.152.zip)**: the full game (Windows, Linux, macOS). It unzips into its own "Livewire v0.0.152" folder.
- **[Livewire v0.0.152.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.152/Livewire%20v0.0.152.exe)**: the Windows game on its own.

Bringing a save over: unzip beside your old version, then **Load Game → Transfer a save**.
