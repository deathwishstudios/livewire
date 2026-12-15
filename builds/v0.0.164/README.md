# Livewire v0.0.164

A turn-based crafting game for every recipe (quality raises base stats by up to 20%), crafting tools and stats, gathering abilities, and a relaxed setting that turns the minigames off.

## New in v0.0.164

- **The crafting game:** every recipe is now made in a few turns. Bars: **Progress** (fill it to make the thing), **Quality**, **Durability** (each action wears it; at 0 the craft breaks and the parts are lost) and **CP** (crafting points that abilities cost). Each turn has a condition: Normal, Hot (quality x1.5), Blazing (x2.5, then Cold) or Cold (x0.5). Quality actions build **Flow** (+10% quality each, up to 10). Number keys or clicks use abilities; **Auto** plays the rest plainly; **Give up** (Esc) loses the parts unless you haven't acted yet. Make 5 / Make all play one craft after another.
- **Quality:** on gear, each 5% quality adds 1% to its base and built-in stats (up to +20% at 100%). It shows on the piece, saves with it, and orbs keep it. Rarity still comes only from orbs. On anything else, quality gives up to +50% XP.
- **Crafting abilities (shared, by level):** Compile 1, Polish 1, Rush Build 2 (250% progress, works half the time), Patch Up 3 (+30 durability), Seize the Spark 4 (+20 CP when Hot or Blazing), Focus 5 (half durability wear for 4 turns), Overdrive 6 (+50% progress for 4 turns), Inspire 7 (+50% quality for 4 turns), Final Pass 9 (quality + 20% per Flow stack, spends Flow). **One per skill:** Hammer Down (Compiling 3), Precision Etch (Data Forging 4), Tight Weave (Thread Weaving 4), Slow Roast (Synthesizing 4), Salt the Key (Encryption 4).
- **Your crafting numbers:** Craftsmanship (progress per action) and Control (quality per action) = 10 + 2 per level; CP = 60 + 4 per level. Gear adds to them.
- **New crafting stats (tier 1):** Craftsmanship +2 to +6, Control +2 to +6, CP +5 to +15, crafting XP 3 to 8%, crafting durability +5 to +10, +1 to +3 unseen levels in one crafting skill. They roll on the new crafting tools and on the skilling outfit.
- **Crafting tools (off-hand):** Copper Build-Hammer (anvil, Compiling 3), Grill-Tongs (anvil, Compiling 4), Etch-Stylus (bench, Data Forging 3), Cipher-Key (bench, Data Forging 4), Weave-Hook (bench, Thread Weaving 3). Each has +1 level in its own skill built in.
- **Gathering abilities:** while gathering, keys 1 to 4: Slow Ring (level 3: the ring closes at half speed for 20 s, ready again after 45 s), Wide Ring (6: twice the window for 20 s, 60 s), Sure Grip (9: the next 3 tries are sure, 90 s), Call the Ring (12: a ring opens now, 60 s). Levels count in the skill you're gathering with. **Milestones:** every 5 levels in a gathering skill, 2% faster tries; every 10, a 3% double-haul chance.
- **Relaxed skilling** (Settings, off by default): no crafting game and no gathering rings. Crafts are played for you plainly on the clock (ordinary quality), for relaxed or AFK play.

## Download

- [Livewire v0.0.164.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.164/Livewire%20v0.0.164.zip): the full game, for Windows, Linux and macOS.
- [Livewire v0.0.164.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.164/Livewire%20v0.0.164.exe): the Windows game on its own, if you already have the folder.
