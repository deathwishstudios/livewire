# Livewire v0.0.147

A CPU budget: Livewire now keeps itself to half of your processor at most, and the F9 readout shows what is drawing the picture.

Big games put nearly all their heavy work on the graphics card. Livewire started as a processor (CPU) renderer, so on some computers it could hold every core at full load, the way a stress test does. This version makes sure that can't happen.

## New in v0.0.147

- **Half the processor at most.** Livewire measures its own share of the processor every two seconds (all cores together). If it stays over 50% for about four seconds, the cells get one size coarser. If they are already at 8px, the frame rate drops to 45, then 30. It steps back one size at a time once the step back would still fit well under the limit. This works on every computer, including ones that report no temperatures.
- **Half the cores.** Drawing on the processor now uses at most half of the cores (never more than 8). It was three quarters.
- **It's quiet.** The budget doesn't pop up or show messages. Press **F9** to see it.
- **What's drawing.** The F9 readout has two new lines:
  - **Drawing:** the graphics card (trace + paint, or trace only), or the processor and why (the card is off in Settings, no usable card was found, the card is still starting, or the guard turned it off).
  - **Livewire CPU:** the game's share of the processor against the 50% limit. It turns amber, with the guard line saying CPU LIMIT: EASING OFF, while the budget is holding the game back.

Next: moving the whole picture onto the graphics card (tracing, painting and showing the frame), so the processor only runs the game itself.

## Files

- **[Livewire v0.0.147.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.147/Livewire%20v0.0.147.zip)**: the full game (Windows, Linux, macOS). It unzips into its own "Livewire v0.0.147" folder.
- **[Livewire v0.0.147.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.147/Livewire%20v0.0.147.exe)**: the Windows game on its own.

Bringing a save over: unzip beside your old version, then **Load Game → Transfer a save**.
