# Livewire v0.0.146

The safety guard: Livewire now watches your computer while it runs and never pushes it too hard.

## New in v0.0.146

- **It reads temperatures and memory** every two seconds, where the computer allows it without special rights. On Windows that's the CPU (or board) temperature and the graphics card's temperature (the reading Task Manager shows). On Linux it's the hardware monitors. Free memory is read everywhere.
- **Warm** (CPU 85°C or graphics card 83°C): the game eases off to 30 fps, with coarser cells and no shadows. It says so, and goes back to normal once things are 6°C cooler.
- **Too hot** (CPU 95°C or graphics card 90°C): the game stops drawing the world and shows a COOLING DOWN screen with the temperatures until they fall, then carries on by itself. Esc still opens the menu so you can save and quit.
- **A graphics card watchdog:** if the card takes far too long over frames, the cells get coarser for the rest of the session. If it nearly stalls twice, the game switches to drawing on the processor, long before Windows would have to reset the card's driver.
- **Always on, whatever the readings:**
  - **The frame rate is always capped:** 60 in play, 30 in menus and on the travel maps, and 10 when the game is in the background.
  - **No busy-waiting:** the game sleeps between frames instead of spinning a core.
  - **Spare cores:** a quarter of the processor's cores are always left free.
- **Low memory** (under 1 GB free) shows a warning.
- **System health readout:** press **F9**, or turn it on in Settings > Display, to see:
  - the CPU and graphics card temperatures;
  - free memory, and Livewire's own memory use;
  - the frame rate and the guard's state.

  It also shows by itself whenever the guard is easing off.
- **Keep it cool** is still there (45 fps, no finer than 6px) but now **off by default**. With the guard watching, machines that can manage it get 60 fps and 2px cells again.

## Files

- **[Livewire v0.0.146.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.146/Livewire%20v0.0.146.zip)**: the full game (Windows, Linux, macOS). It unzips into its own "Livewire v0.0.146" folder.
- **[Livewire v0.0.146.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.146/Livewire%20v0.0.146.exe)**: the Windows game on its own.

Bringing a save over: unzip beside your old version, then **Load Game → Transfer a save**.
