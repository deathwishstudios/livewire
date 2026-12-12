# Livewire v0.0.139

A fix for a freeze in the Boot Sequence, from a tester report.

## New in v0.0.139

- **Smooth Boot Sequence.** On a New Game, partway through the Boot Sequence the game lurched and froze, then rushed through the rest. The freeze was the graphics card getting ready (compiling its shaders, which takes seconds on some machines) on the world's first frame, right on the "Calibrating optical glyph matrix" line. It now gets ready in the background while the title screen is up.
- **Nothing waits for the graphics card.** If it isn't ready yet when the world appears, frames are drawn on the processor until it is, so First Capture and the Boot Sequence always play through without a hitch.

Everything from v0.0.137 (Port 80) and v0.0.138 (the save transfer fix) is in this version too.

## Files

- **[Livewire v0.0.139.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.139/Livewire%20v0.0.139.zip)**: the full game (Windows, Linux, macOS). It unzips into its own "Livewire v0.0.139" folder.
- **[Livewire v0.0.139.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.139/Livewire%20v0.0.139.exe)**: the Windows game on its own.

Bringing a save over: unzip beside your old version, then **Load Game → Transfer a save**.
