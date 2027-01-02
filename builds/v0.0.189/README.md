# Livewire v0.0.189

Seeding, all-new crafting and the Night Fair.

## New in v0.0.189

- **Seeding, a new skill:** grow things on your own plot. Place small, medium and large patches in build mode, plant a seed, water it, and cut it when it's grown. It grows while you're away, and a grown plant waits for you.
- **Eight plants to grow:** Copper Root, Static Cotton, Fever Pepper, Lantern Gourd, Pixel Grapes, Echo Mushroom, Sunless Flower and Endless Fig, from Seeding 1 to 10. Each does one thing in whatever you make with it, at any level.
- **Two mixed plants:** nobody sells these seeds. Grow two certain plants side by side and cutting one gives you one: Spark Thistle from Static Cotton and Fever Pepper, Night Bell from Lantern Gourd and Echo Mushroom.
- **Window Corn, a trade plant:** the Neighbourhood's own plant, at Seeding 10. Weave its husks into a sack and pop the ears over a fire for Midnight Popcorn, which sells well.
- **Wilting:** a plant can wilt as it grows, but seldom, and less the higher your level. Water, patch feed or ash help, and a wilting plant can be saved with a tonic or the shears.
- **The Host:** a new store at the end of the strip mall: seeds, patch feed, tonic, the seeding tools and a few grown plants. It buys what you grow.
- **Seeds from other skills:** once you're a plant's level, its seed can turn up while you mine, chop, net, cook, smelt, hack, run the rooftops or fight.
- **Crafting in steps:** every recipe is new. Raw materials become parts, and parts become the finished thing. Every craft takes something from all four gathering skills, and a fire makes 5 at a time.
- **Leftovers:** crafts leave ash, sawdust, scraps, filings, thread ends and burnt chips, and every one is useful to another skill.
- **Every craft rolls a rarity:** White, blue, yellow or, very rarely, orange. You see the odds before you start. Levels above the recipe, Quality, crafting gear and an extra from Hacking (X) all raise them.
- **Orange crafts:** Every kind of gear, meal, polish, lining, charm and supply has a named orange version with something only it does. 53 pieces of gear have a picture of their own.
- **Meals:** five meals for the grill. Each heals you and gives one boost for 10 minutes.
- **Linings, charms, polishes:** sew a lining into any chest piece, hang a charm on any weapon, or rub on a polish for 10 minutes.
- **New rings, chip and furniture:** the Root, Static and Echo Rings, the Echo Chip (spells may go off twice), and a Fever Stove, Thistle Hedge, Echo Chimes and Sunless Vase for your plot.
- **Two outfits, not one:** the Copper Field is now for gathering only. The new Copper Toolchain is for crafting. Wear all five pieces of one and mobs leave you alone unless you attack first. What your pieces had already rolled is kept.
- **The Porch Light:** your plot comes with a light that strikes mobs that wander in. The Root Directory sells three better ones.
- **More orbs:** White mobs hold one about 1 time in 7, blue ones 2 in 5, yellow ones always 1 or 2, and orange ones 3 to 5.
- **Stores sell more:** Ore, logs, packets, and simple parts, for more than it costs to gather them yourself.
- **Resources tab:** it has pages now (mouse wheel), and the new things have pictures.

Code: `src/seeding.rs`, `src/tend.rs`, `src/plants.rs`, `src/host.rs`, `src/crafting.rs`, `src/jackpot.rs`.

- **Data-Blade fix:** a dash-strike at a mob with a wide body pushed it along for ever without cutting it. It cuts now (`step_dash`).

## The Night Fair (new in v0.0.189)

- **The Night Fair:** the Neighbourhood's second dungeon, for levels 8 to 10: the travelling fair that set up in the park by the pond one night and never packed up. Walk in at the ticket booth. Eight rooms, and which door leads where is rolled fresh every time you go in: the Gate (safe, with a stash, a task board and a trophy board), the Midway, the Hall of Mirrors, the Carousel, the Coaster, the Prize Tent, the Fortune Teller's Tent and the Big Top. (`src/fair.rs`)
- **Six new mobs:** each one is made of its room and lives nowhere else. Notification (the Midway's strongman bell), Lookalike (the Hall of Mirrors), Carousel Ad, Up Next (the Coaster), Clickbait (the Prize Tent) and Targeted Ad (the Fortune Teller's Tent). Every one has four attacks of its own: a White one uses one of them, and each colour above it adds another. (`src/fairlooks.rs`, `src/fairfights.rs`)
- **The Barker:** the Night Fair's boss, level 10, hanging over the ring in the Big Top, and the door drops shut behind you. Spin the Wheel: the colour it stops on says what's coming. Autoplay: faces get up out of the crowd and fire until you break them. Limited Time Offer: rings of hands close in, each with one way out. At half his life the lamps go out, and then it's Down He Comes: get off his mark. (`src/barker.rs`)
- **Four uniques:** your first win leaves all four, to take one; after that, 1 win in 4 has one. Headfirst (helm): 12% more damage to anything below you. Many Hands (gloves): every 8th hit is followed by a second hand that hits for half. Captive Audience (ring): 3% more Power for each enemy that has noticed you, up to 15%. The Trapeze (boots): you hang in the air a moment after a dash, and a dash soon after goes 30% further. (`src/fairgear.rs`)
- **Five green sets:** each fair mob drops pieces of its own set, and the Barker two of any. Stampede (melee, Carousel Ads), Front Car (ranged, Up Nexts), Reflection (magic, Lookalikes and Targeted Ads), Split Seam (gathering, Clickbaits) and High Score (crafting, Notifications). (`src/rolls.rs`)
- **Night Fair supplies:** every fair mob's part makes something you use from the Resources tab for 3 minutes. Winning Streak: each kill gives 2% more Power for 10 seconds, up to 10%. Extra Pair of Hands: attack 10% faster. Ride Ticket: move 10% faster. Front Row Seat: shots and spells fly 15% faster. Lucky Stuffing: gear, orbs and parts drop 15% more often. Good Reading: 1 ranged hit in 10 misses you. (`src/schoolgear.rs`)
- **Night Fair gear:** every part makes a piece of gear too. Ringer (ring): your crits also hit everything close by for a fifth. Two-Faced Locket (necklace): hits from behind do 15% less. Bit and Bridle (ring): each hit in a row does 1% more, up to 10%. Lap Bar (trousers): your next hit after a dash does 20% more. Stitched Shut (cloak): under 30% Bandwidth you take 15% less. Saw It Coming (necklace): dodge through a shot and your next hit does 25% more. (`src/fairgear.rs`)
- **Night Fair tasks:** from Execution 8 the task boards and the SysAdmin Terminal can send you after the fair's mobs. (`src/sysadmin.rs`)
- **Picking your prize:** the loot box of a boss's first win now says that you take one orange piece and the others fade, and Take all leaves those for you to choose from. It also numbers every line: 0, - and = take the 10th, 11th and 12th. (`Game::loot_event`)
- **Shut doors:** walk into a dungeon door that leads nowhere this visit, or one that's shut for a boss fight, and it now says so. (`School::shut_at`)
- **Dungeon doors:** going into either dungeon no longer makes the game stutter: both are kept ready, so only the one you enter is swapped in. (`Map::load_dungeon`)
- **Encyclopedia:** new pages for the Night Fair, its mobs, its boss, its supplies, its gear and its sets. (`src/encyclopedia.rs`)

## Download

- [Livewire v0.0.189.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.189/Livewire%20v0.0.189.zip): the full game, for Windows, Linux and macOS.
- [Livewire v0.0.189.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.189/Livewire%20v0.0.189.exe): the Windows game on its own, if you already have the folder.
