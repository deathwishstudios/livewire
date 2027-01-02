# Livewire v0.0.191

The Neighbourhood's third dungeon is on fire, and you have to find the door.

## New in v0.0.191

- **The Back Rooms:** The Neighbourhood's third dungeon, for levels 11 to 15: a house you once lived in, gone on too long and on fire. It isn't on your map. Somewhere out there one front door is standing open with a light behind it. Go in, and your map marks it until it moves to another house, every half an hour or once you beat the boss. Eight rooms, and which door leads where is rolled fresh each time: the Landing (safe, with a stash, a task board and a trophy board), the Atrium, the Hallway, the Stairwells, the Flooded Lobby, the Ceiling Crawl, the Kitchen and the Living Room. You can't save your place inside: a save made there opens on the porch.
- **Burning walls:** Past the Landing every wall and ceiling in there is on fire. Touch one and it burns, and again every half second you stay on it. Thermal resistance helps. The doorways are cool.
- **Six new mobs:** Each one is made of its room and lives nowhere else. Zombie Process (the Atrium), Infinite Loop (the Hallway), Stack Overflow (the Stairwells), Data Leak (the Flooded Lobby), Garbage Collector (the Ceiling Crawl) and Runaway Process (the Kitchen). Every one has four attacks of its own: a White one uses one of them, and each colour above it adds another.
- **The Kernel Panic:** The Back Rooms' boss, level 15, in the Living Room, and the door shuts behind you. Stack Trace: lines of fire with gaps to fly through. Overheat: its heat goes out in rings. Crash Dump: what it throws up hangs in the air before it falls. At half its life the lights go out, only the fire shows, and it has one more: Power Cut.
- **Four uniques:** Your first win leaves all four, to take one; after that, 1 win in 4 has one. Smoke Alarm (hood): a hit that leaves you under a third of your Bandwidth stuns everything within 8 tiles for 2 seconds, every 45 seconds. Last Match (wand): whatever you beat burns everything within 6 tiles for 30% of the last hit. Blackout (boots): a dash puts out every enemy shot within 6 tiles, every 20 seconds. Off and On Again (ring): a hit that would beat you leaves you with half your Bandwidth instead, every 10 minutes.
- **Five green sets:** Each Back Rooms mob drops pieces of its own set, and the Kernel Panic two of any. Forced Entry (melee, Zombie Processes), Fire Escape (ranged, Infinite Loops), Gas Leak (magic, Runaway Processes and Data Leaks), Moving Day (gathering, Garbage Collectors) and Fixer-Upper (crafting, Stack Overflows).
- **Back Rooms supplies:** Every mob's part makes something you use from the Resources tab for 3 minutes. Welcome Mat: mobs you beat come back twice as fast. Fisheye Lens: lock on from a third further away. Banister Wax: the part of a dash where nothing can hit you lasts a quarter longer. Rising Damp: whatever you hit does 10% less damage to you for 3 seconds. Fire Blanket: burning walls hurt half as much and Thermal hits do 15% less. Pilot Light: your hits burn for another 10% over 3 seconds. Each has finer versions and an orange one.
- **Back Rooms gear:** Every part makes a piece of gear too. Only Child (ring): 10% more damage while only one enemy has noticed you. Hold Your Breath (necklace): stand still for a second and you do 15% more until you move. Missed Step (trousers): every tile you drop adds 1% to your next hit, up to 20%. Soaked Through (cloak): a quarter of every hit comes out of you slowly, over 4 seconds. Drop Ceiling (cloak): hits from above you do 15% less. Left It On (ring): 1% more damage for every second you aren't hit, up to 12%.
- **Back Rooms tasks:** From Execution 11 the task boards and the SysAdmin Terminal can send you after its mobs.
- **Mobs run at safe places:** Now and then a small pack of Web Crawlers or Spambots runs at the stores, at your plot or at the green by the way in from Port 80. The Watching Sky burns each of them up with one stare. They give no XP and no loot: it's only something to see.
- **More hit points as you level:** Every Bandwidth level past 10 adds 2 to your hit points (120 at level 20, 180 at 50, 278 at 99). Energy cells heal a share of them, so they grow too.
- **Cleaner house fronts:** The black panels on house walls are gone. Only their glowing outline comes and goes, and the wall, windows and doorbell cam show through.
- **The Proctor fights fair:** The Exam Hall has an aisle through its desks, and the Proctor comes to you wherever you stand and doesn't walk off mid-fight.
- **Skill unlock pages filled in:** Gathering, Seeding, crafting and Execution list what each level opens, and passives no longer say "Passive" twice.
- **Crafting keys:** Enter or 1 makes one, 5 makes five, A makes all. Giving up part way through asks first, since the parts would be lost.
- **Saves keep your place:** A game saved on a Rooftop run roof or inside a locked house opens right there (at the house's front step), and if something is in the way now, it says so.
- **Backdoors:** Holding a move key after coming out of one no longer flips you in and out.
- **Flying out of the apartment:** You dip under the door frame and go out, instead of hanging above the red plane.
- **Travel map:** Place names keep a clear gap from each other, and while you're on a journey the panel says that closing the map stops you.
- **Build mode:** A long list of needs goes on a line of its own in full-size letters, and pieces that share a key show which one you're on ("2 of 9").
- **Level-ups:** Damage numbers and words like RESIST stay below the LEVEL UP banner.
- **Small words:** Clicking a probe says it's for locks, and the Toolkit's top line fits its window.
- **Smoother first start:** If your graphics card takes a while to start, the city no longer arrives in one long frame.
- **One name for the hatch:** The locked hatch is called that everywhere now. Before, the lock screen called it the Darknet hatch.
- **Prompts where you look:** Shops, hatches, Gravesalt machines and the boards in a dungeon's first room only offer themselves while you're facing them, not with your back to them.
- **New plants look new:** A plant you've just put in is a small shoot in a little heap of soil, and a Copper Root stays down in the soil until it's grown.
- **Encyclopedia:** Pages for the Back Rooms, its mobs, parts, supplies and gear, and its sets and uniques on the pages for those.

Code: `src/backrooms.rs`, `src/backs.rs`, `src/backgear.rs`, `src/backfights.rs`, `src/backlooks.rs`, `src/runins.rs`.

## Download

- [Livewire v0.0.191.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.191/Livewire%20v0.0.191.zip): the full game, for Windows, Linux and macOS.
- [Livewire v0.0.191.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.191/Livewire%20v0.0.191.exe): the Windows game on its own, if you already have the folder.
