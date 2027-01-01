# Livewire v0.0.179

> **KNOWN CRASH: don't use this version.** The game hard crashes as soon as you leave your apartment through the portal. The game was still showing the "Press E" label for your front door as you went through the portal, and looked for that door in Port 80, where it doesn't exist. **Fixed in [v0.0.188](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.188/Livewire%20v0.0.188.zip):** please use that version or a newer one.

Quick, hard fights you can follow, new attacks for Orange mobs, weaknesses, and a clearer GEAR tab.

## New in v0.0.179

Mobs die fast and really hurt you. All of it is in `src/balance.rs`
(`HITS_TO_KILL`, `HITS_TO_FALL`, `HURT_PER_LEVEL`, `HIT_FLOOR`,
`BURNOUT_HITS`, `FIRST_ATTACK`, `MOB_LEECH`).

| At your level | Hits to destroy it | Its shots to bring you down |
|---|---|---|
| White | 1 to 2 | 5 to 7 |
| Blue | 2 to 4 | 4 to 5.5 |
| Yellow | 5 to 8 | 3.2 to 4.5 |
| Orange | 10 to 12 | 2.8 to 3.6 |
| Red (bosses) | 12 to 15 | 2.6 to 3.2 |

- One hit is one cut, shot or bolt landing, in plain gear of the mob's level. Weak and Resist, crits, Stealth and the big abilities still count for more or less than one.
- Where a mob sits in its range goes by its kind (a Tracking Cookie is frail, a Trojan Gift tough). Hardened puts it at the top, Hasted at the bottom.
- The right column is from 100 Bandwidth with no armour. No half second ever takes more than 40% of your Bandwidth.
- Kill XP goes by what a mob is worth, not its life, so it hasn't dropped.

## Fights you can follow (new in v0.0.179)

- **Rarity:** a glowing outline round a mob's whole shape: blue, yellow, orange, red for bosses. White mobs have none.
- **Shots:** a white centre with an edge in the style's colour: red melee, green ranged, blue magic.
- **Attacks by rarity:** White 1, Blue 2, Yellow 3, Orange 4, on their own (no shared patterns). Fewer shots, each hitting harder.
- **Orange attacks:** every mob but the Proctor has one only Orange ones use (Slideshow, Reply All, Pay Up, Drag Select and the rest), with a warning and a way through. Yellow Strings also get Tug.
- **One move each:** it travels in plain sight with a trail, never through walls, never from nowhere.
- **Weaknesses:** melee mobs fear magic, ranged mobs fear melee, magic mobs fear ranged (30% more or less; WEAK and RESIST say so).
- **Who joins:** only the group you attacked, until the fight ends or you hit another.
- **Equipment tab:** what you wear on its own, or compared (C). Loadouts follow pieces changed by orbs and merging.
- **Saving in the School:** a save made inside loads right outside its front door. The same goes for every dungeon to come.
- **GEAR tab:** the bag's list shows two pieces at a time (scroll, or [ and ]), so the stats always fit.
- **Abilities that work on mobs:** Buffer Overflow breaks a Shielded mob's shield; Hardened Node stops pulls and reeling; a Honeypot draws mobs; Infinite Loop slows their attacks and moves; Corrupt stops a Leeching mob healing.
- **Sentinel Node:** mobs nearer it than you shoot it, and it breaks early after half your max Bandwidth in damage.

## Download

- [Livewire v0.0.179.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.179/Livewire%20v0.0.179.zip): the full game, for Windows, Linux and macOS.
- [Livewire v0.0.179.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.179/Livewire%20v0.0.179.exe): the Windows game on its own, if you already have the folder.
