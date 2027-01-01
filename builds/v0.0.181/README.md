# Livewire v0.0.181

> **KNOWN CRASH: don't use this version.** The game hard crashes as soon as you leave your apartment through the portal. The game was still showing the "Press E" label for your front door as you went through the portal, and looked for that door in Port 80, where it doesn't exist. **Fixed in [v0.0.188](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.188/Livewire%20v0.0.188.zip):** please use that version or a newer one.

Three School mobs with nightmare looks, and three small fixes.

## New in v0.0.181

The School's mobs drawn as the school dreams everyone has had
(`src/process.rs`): torn, slipping rows, ghost edges and live text.

| Mob | Its look | How you see its attack coming |
|---|---|---|
| Two-Factor | Late: two hallway clocks that won't agree on the time | the minutes run up to nine o'clock, then LATE in red |
| Stale Cache | No Seat: the same figure in every seat of a lunch table | they look up one by one, then all at once in red |
| Bounceback | No Way Out: the gym's exit, whose doors open on the same doors | they open wider, then fly open on static: GO BACK |

- **Easy to hit:** their hit boxes fit what you see.
- **Signs you can read:** their words are big enough to read from across a fight.
- **One Enter puts gear on:** on the GEAR tab, Enter puts a piece straight on when the slot is empty. With something on already, the first Enter shows the two side by side and says which piece the next one puts on.
- **True to the Library:** the Encyclopedia says what the Copy-Paste really does: it stands between the shelves, and its attacks are described as they work.
- **No black edges:** the world fills the whole window at every cell size.

## Download

- [Livewire v0.0.181.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.181/Livewire%20v0.0.181.zip): the full game, for Windows, Linux and macOS.
- [Livewire v0.0.181.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.181/Livewire%20v0.0.181.exe): the Windows game on its own, if you already have the folder.
