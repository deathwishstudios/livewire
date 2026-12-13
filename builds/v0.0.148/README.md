# Livewire v0.0.148

The graphics card draws the whole picture, and the safety guard never changes your settings.

This is the first of two steps moving Livewire's drawing onto the graphics card, the way big games work.

## New in v0.0.148

- **The card draws the glyphs too.** Until now the card worked out what each cell sees and its colour, then sent it all back to the processor, which drew every glyph across many cores. Now the card picks the glyphs and draws every pixel as well, including Port 80's falling data and the Colosseum's petals. The processor only copies the finished picture and runs the game itself.
- **It looks exactly the same.** The card follows the same rules as the processor, checked pixel by pixel in the tests.
- **Older cards:** if a card can't do the new step, the card works out the picture and the processor draws the glyphs, as before (under the CPU budget).
- **Your settings are yours.** The safety guard no longer changes the frame rate, detail or shadows by itself. Its guard rails now limit how much of your computer the game may use. If the game reaches them, it rests between frames and runs slower, and lowering the graphics settings is your choice:
  - **CPU budget:** at most half the processor. Over it, the game rests longer after each frame until it's back under.
  - **Warm** (CPU 85°C or card 83°C): the game rests as long as each frame took to make, so it does at most half the work. It tells you.
  - **Too hot** (CPU 95°C or card 90°C): it runs at a crawl (nine parts rest to one part work) and tells you. The cooling-down screen is gone: the game never stops by itself.
  - **Always:** never more than 60 fps (30 in menus, 10 in the background), sleeping between frames, and at most half the cores when the processor draws.
  - **The card's work comes in pieces:** each frame goes to the card in pieces of rows, sized so none runs long. Windows resets a graphics driver that's busy on one piece of work for 2 seconds, so this keeps that from happening. It replaces the old watchdog, which made the cells coarser or switched to the processor.
- **The travel map** plays at your own settings now (60 fps, your cell size, shadows).
- **F9** names the card on its Drawing line, e.g. "Graphics card (full, NVIDIA GeForce ..., Dx12)".

Next (v0.0.149): the card sends the finished picture straight to the screen, synced to your monitor, so even the copying leaves the processor.

## Files

- **[Livewire v0.0.148.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.148/Livewire%20v0.0.148.zip)**: the full game (Windows, Linux, macOS). It unzips into its own "Livewire v0.0.148" folder.
- **[Livewire v0.0.148.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.148/Livewire%20v0.0.148.exe)**: the Windows game on its own.

Bringing a save over: unzip beside your old version, then **Load Game → Transfer a save**.
