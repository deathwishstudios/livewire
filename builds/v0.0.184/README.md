# Livewire v0.0.184

> **KNOWN CRASH: don't use this version.** The game hard crashes as soon as you leave your apartment through the portal. The game was still showing the "Press E" label for your front door as you went through the portal, and looked for that door in Port 80, where it doesn't exist. **Fixed in [v0.0.188](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.188/Livewire%20v0.0.188.zip):** please use that version or a newer one.

Faster drawing, shorter Free travel, and a Notices page.

## New in v0.0.184

- **Faster drawing:** the game draws quicker everywhere outdoors, most of all in Port 80's streets, with exactly the same picture. v0.0.183 had made the Neighbourhood slower; that is more than made up. Each block of the map now also remembers the widest empty gap in it, so a ray flies through without checking every tile, and stashes that aren't out cost nothing (`Map::build_blocks`, `Map::sleep_parts`, `cast` in `src/render.rs`, `src/trace.wgsl`).
- **Shorter Free travel:** with PATH set to FREE, the area travel map finds the short way through the city's passages (`travel::ACROSS`). From your door the Gravesalt machine is about 820 tiles away instead of 3,617, and the Neighbourhood about 1,850 instead of 2,900.
- **Clearer travel map:** the Neighbourhood's stores go by shorter names, with more room between them.
- **Build mode:** a piece you can't pay for lists only what you're still short of.
- **Small fixes:** the Darknet's hatch counts down while an alarm has it shut, Bits have commas in the bag too, and falling out of the bottom of the city no longer says you flew.
- **Notices:** a new page on the main menu for things to know about the game itself. The first is about Gravesalt, the coin in the game:

> **Gravesalt ($GRAVESALT) is a fictional coin that DOES NOT exist.** It is a
> currency for this game's setting. As of making this, there is NO real coin
> that this is in ANY way connected to, and there are ZERO plans for one in the
> future. It is only a fictional coin for a fictional setting.

## Download

- [Livewire v0.0.184.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.184/Livewire%20v0.0.184.zip): the full game, for Windows, Linux and macOS.
- [Livewire v0.0.184.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.184/Livewire%20v0.0.184.exe): the Windows game on its own, if you already have the folder.
