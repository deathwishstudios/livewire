# Livewire v0.0.150

Graphics presets, a settings recommendation you choose from, a Max frame rate setting, lighter use of the graphics card's memory, and efficiency mode while alt-tabbed.

## New in v0.0.150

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

## What to test

- Settings > Display: each preset, and Recommend settings. What does it suggest on your PC, and do the frame rates it shows match what you see in game?
- Max frame rate at 30, 45 and 60.
- F9: the card memory shown next to Livewire's memory.
- Alt-tab on Windows: Task Manager may show the green leaf (efficiency mode) while you're away.

## Files

- **[Livewire v0.0.150.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.150/Livewire%20v0.0.150.zip)**: the full game (Windows, Linux, macOS). It unzips into its own "Livewire v0.0.150" folder.
- **[Livewire v0.0.150.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.150/Livewire%20v0.0.150.exe)**: the Windows game on its own.

Bringing a save over: unzip beside your old version, then **Load Game → Transfer a save**.
