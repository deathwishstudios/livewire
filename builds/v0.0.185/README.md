# Livewire v0.0.185

> **KNOWN CRASH: don't use this version.** The game hard crashes as soon as you leave your apartment through the portal. The game was still showing the "Press E" label for your front door as you went through the portal, and looked for that door in Port 80, where it doesn't exist. **Fixed in [v0.0.188](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.188/Livewire%20v0.0.188.zip):** please use that version or a newer one.

Crack the Neighbourhood's locked houses, go inside, and bring back furniture and sneaky gear found nowhere else.

## New in v0.0.185

- **Locked houses:** from Hacking 10, three of the Neighbourhood's houses are locked at a time, with a big violet padlock glowing over the roof that you can spot from the air. Crack the front door and go inside. The lock is harder than a smart lock, saved passwords don't fit it, and a failed brute force shuts it for a minute. The door locks behind you when you leave, and a different house is locked within 10 minutes (`src/secrets.rs`, `HackKind::House`).
- **Three rooms:** the Quiet Party, the Live Feed and the Room Inside. You don't know which one is behind a door until you're in (`src/places.rs`).
- **House stashes:** 100 to 200 Bits, 6 to 10 pieces of stolen data, 2 to 4 of a material found in no other room, a rare part in 1 of 2, a common blueprint in 1 of 5, the room's own blueprint in 1 of 3 until you know it, and furniture in 1 of 4 (`crypto::house_loot`).
- **Somebody home:** about 1 time in 3 one tough yellow mob is waiting inside. It drops twice as much as usual.
- **Three sneaky pieces:** new recipes that go with the Ghost outfit, made from what only the houses hold. The Muted Cloak (Read receipts): for 2 seconds after a dash nothing new can notice you. The Dead Pixel Pendant (Dead pixels): hits on something that hasn't noticed you do 3 times the damage, not 2. The Nested Trousers (Empty folders): mobs that lose sight of you give up looking in half the time.
- **Six pieces of furniture:** the Typing Chair, Seen Lamp, Watching TV, The Listener, Room in a Room and Lamp on a Lamp, for your plot in build mode (`src/build.rs`, `house_furn`).
- **Crashing or saving inside:** your loot grave waits outside the front door, and a save made inside loads there.
- **Small fixes:** the Gear tab's messages no longer cover what your gear does, build mode tells you when you're looking too far down to reach your plot, the probe's line stays clear of the word OPEN in the hacking window, and a task to destroy Faded Memories is spelled right.

## Download

- [Livewire v0.0.185.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.185/Livewire%20v0.0.185.zip): the full game, for Windows, Linux and macOS.
- [Livewire v0.0.185.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.185/Livewire%20v0.0.185.exe): the Windows game on its own, if you already have the folder.
