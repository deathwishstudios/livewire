# Livewire v0.0.151

Two new graphics card settings: trace part of the picture each frame, and cached lighting. Both off by default.

## New in v0.0.151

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

## What to test

- Trace part of the picture at Half and Quarter: the fps gain (F9), and how it looks standing still, turning, flying fast and in combat.
- Cached lighting on and off: the fps in Port 80 and indoors (F9), and whether the shadows look right.

## Files

- **[Livewire v0.0.151.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.151/Livewire%20v0.0.151.zip)**: the full game (Windows, Linux, macOS). It unzips into its own "Livewire v0.0.151" folder.
- **[Livewire v0.0.151.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.151/Livewire%20v0.0.151.exe)**: the Windows game on its own.

Bringing a save over: unzip beside your old version, then **Load Game → Transfer a save**.
