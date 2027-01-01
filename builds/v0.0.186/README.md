# Livewire v0.0.186

> **KNOWN CRASH: don't use this version.** The game hard crashes as soon as you leave your apartment through the portal. The game was still showing the "Press E" label for your front door as you went through the portal, and looked for that door in Port 80, where it doesn't exist. **Fixed in [v0.0.188](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.188/Livewire%20v0.0.188.zip):** please use that version or a newer one.

The School, finished: 12 new recipes, a lobby with a stash and boards, and the Proctor's new look.

## New in v0.0.186

- **The Proctor's new look:** the School's boss is now the dream where the one who walks the rows has stopped at your desk. It stands far over you, bent right down, reading what you wrote while your time runs out. It leans closer as its next attack gets near, and its sign says STOP when it comes. It fights just as it did (`src/process.rs`, `over`)
- **School supplies:** every School mob's part now makes something you use from the Resources tab for 3 minutes. Passing Period: cooldowns run 15% faster. Correction Pen: 10% more crits. Culture Dish: 3% of your damage comes back as Bandwidth. Packed Lunch: Bandwidth refills twice as fast out of a fight. Rubber Soles: dashes go 15% further. The Cheat Sheet starts your next craft with Quality a quarter full (`src/schoolgear.rs`)
- **School gear:** every part makes a piece of gear too, each with something no rolled stat does. Second Hand (necklace): dodge through a shot and every cooldown is a second shorter. Red Underline (ring): your first hit on each enemy always crits. Specimen Cloak: a kill gives back 3% Bandwidth. Carbon Copy (ring): every 8th hit lands twice. Lunch Line Trousers: your Buffer starts to refill after 2 seconds, not 3. Gym Shorts: whatever hits you up close is thrown back (`src/schoolgear.rs`)
- **The School stash:** a run of lockers in the Front Hall, one standing open. It's the bank, so you can put your finds away between rooms (`src/honours.rs`)
- **The task board:** a pinboard in the Front Hall that does what the SysAdmin Terminal does: kill tasks, bounties and orbs for points (`src/honours.rs`)
- **The trophy board:** a brass-framed board in the Front Hall: how many times you've beaten the Proctor, your best time and what it can drop. Every win is timed now (`src/honours.rs`)
- **Encyclopedia:** new pages for the School's supplies, its gear, its stash and its two boards, and every School part's page says what it makes (`src/encyclopedia.rs`)
- **Keys in the Resources tab:** the arrows pick one of the things you can use there and Enter uses it. They used to move around the hidden Items tab. The bar behind each one now runs the whole length of its line. (`Inventory::usable_res`)
- **Every store on the map:** in the city, the area travel map now names every store there, however far off, with an arrow pointing to it. If places are still out of view, it says how many and what to do. (`places_out_of_view` in `src/main.rs`)
- **Clearer hotbar help:** the help on screen says that keys 1 to 0 use their slot at once. The wheel picks a slot, and your Use key uses it. (`help_lines` in `src/main.rs`)

| Part | From | Supply | Gear |
|---|---|---|---|
| One-time code | Two-Factor | Passing Period | Second Hand |
| Red ink | Autocorrect | Correction Pen | Red Underline |
| Sample culture | Sandbox Sample | Culture Dish | Specimen Cloak |
| Blank page | Copy-Paste | Cheat Sheet | Carbon Copy |
| Cache crumbs | Stale Cache | Packed Lunch | Lunch Line Trousers |
| Bounce rubber | Bounceback | Rubber Soles | Gym Shorts |

Supplies take 2 parts and gear takes 8, with a few common materials.

## Download

- [Livewire v0.0.186.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.186/Livewire%20v0.0.186.zip): the full game, for Windows, Linux and macOS.
- [Livewire v0.0.186.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.186/Livewire%20v0.0.186.exe): the Windows game on its own, if you already have the folder.
