# Livewire v0.0.149

The graphics card puts each frame on the screen itself, rays cross open air faster, and Livewire reconnects to the card after a driver reset.

## New in v0.0.149

The second step of moving Livewire's drawing onto the graphics card, plus two more improvements.

- **The card puts each frame on the screen itself.** The world it draws stays on the card. The processor only draws the HUD, menus and effects, as a layer the card lays over the world. The whole picture is no longer copied back to the processor and out to the window every frame. It looks the same; the tests check the card's composed frame against the processor's.
  - A few ability effects need the world's own pixels (Race Condition's cold tint, the heat hazes, System Restore's wipe, Air Gap's grey edges, Failsafe Reboot's dimming): on the frames they run, the world is fetched from the card first.
  - Screen shake and the punch-in when an ability goes off are done on the card.
  - If the card ever can't show a frame, the processor shows it the old way.
- **Vsync** (Settings > Display, on by default): frames wait for the monitor's refresh, so there's no tearing. Off: Livewire's own 60 fps limit only, which can tear. Never more than 60 fps either way. On monitors faster than 60 Hz, 60 fps with vsync can judder slightly; try it off if it does.
- **Faster across open air:** rays check 32 x 32-tile squares before the 8 x 8 blocks inside them, so they cross big empty stretches (Port 80's canyon, the court, the sky) in big jumps. In Port 80 that's about half the steps, with exactly the same picture.
- **Reconnecting to the card:** if the graphics driver is reset, Livewire waits a moment and reconnects (up to three times a session), drawing on the processor meanwhile, instead of staying on the processor for the rest of the session. It says when it does.
- **F9** says "on screen" when the card shows the frames; the stats bar says "gpu full+screen".

## What to test

- Does F9's Drawing line say "Graphics card (full, on screen, ...)"?
- Does it all look the same as v0.0.148? Especially ability effects that tint or warp the screen, screen shake, the pause menu and the travel map.
- Vsync on and off (Settings > Display): smoothness, tearing, judder.
- Alt-tab, resizing the window, fullscreen.
- fps in Port 80 looking across the canyon and the court.

## Files

- **[Livewire v0.0.149.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.149/Livewire%20v0.0.149.zip)**: the full game (Windows, Linux, macOS). It unzips into its own "Livewire v0.0.149" folder.
- **[Livewire v0.0.149.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.149/Livewire%20v0.0.149.exe)**: the Windows game on its own.

Bringing a save over: unzip beside your old version, then **Load Game → Transfer a save**.
