# Livewire v0.0.187

> **KNOWN CRASH: don't use this version.** The game hard crashes as soon as you leave your apartment through the portal. The game was still showing the "Press E" label for your front door as you went through the portal, and looked for that door in Port 80, where it doesn't exist. **Fixed in [v0.0.188](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.188/Livewire%20v0.0.188.zip):** please use that version or a newer one.

The three hidden rooms are there because of what lives in them, and now it can be home.

## New in v0.0.187

- **The hidden rooms' bosses:** each of the three hidden rooms is there because of what lives in it, and now it can be home. They're level 10 and Unique, they match their rooms, and at half their life each one changes how it fights. Leave or crash, and it's whole again next time. (`src/bosses.rs`, `src/bosslooks.rs`, `src/lair.rs`)
- **The Night Underfoot:** the Street Overhead's boss: the night under the street, sat up, with the stars still in it. Rising Stars: patches of the floor light up, then go up in columns. Constellation: stars round you are joined by lines that hurt, then draw in. Stolen Light: it takes a house's light and throws it, it breaks into a ring with one gap, and that house stays dark until you win. At half its life it sinks into the street and comes up somewhere else: only the rings on the floor show where.
- **The Backlog:** the Waiting Room's boss: a thing made of waiting chairs, with a number that is never yours. Take a Seat: rows of chairs fly across the room with one empty aisle. The Queue: shots line up along the way you flew. Now Serving: rings of tickets with one gap, and your hits count double while it calls. At half its life its sign says FULL, it climbs onto the ceiling, and its attacks run into each other.
- **Under the Bed:** the Long Fall's boss: a bed adrift in the dark, and what was always underneath it. It falls with you. Grab: a cage of red light shows where a hand will close. Toss and Turn: the furniture swings round the room with gaps in it. Lights Out: you see only its face and what it throws. At half its life it hides, and its arms come up round the bed you started on.
- **One is always home:** the keyhole that leads to it has a bright red edge round it that you can see from far off. It moves to another room every 30 minutes, or as soon as you beat it. (`Secrets::step_home` in `src/secrets.rs`)
- **Three special pieces:** the first win against each boss leaves its orange piece for sure, then about 1 win in 4. Priority Ticket (necklace): go 10 seconds without an ability and the next has no cooldown. The Covers (cloak): a hit that leaves you under a quarter of your Bandwidth is followed by 3 seconds when nothing hurts, once a minute. Star Map (gloves): everything you lock at once is joined by lines, and a hit on one does a fifth as much to the others. (`src/lair.rs`)
- **Three trophies:** about 1 win in 10 leaves a trophy for your plot: Now Serving You, The Guest or A Piece of the Night. In build mode they're on the 0 key. (`trophy` in `src/build.rs`)
- **Encyclopedia:** new pages for the three bosses and how to find the one that's home, and for their pieces and trophies. (`src/encyclopedia.rs`)
- **Small School fixes:** the Front Hall's doors have their green tags from where you come in, even behind a board. E from a few steps off a board talks about the board, not a door. Breaking one of the Proctor's copies says it was a copy. (`src/main.rs`, `src/school.rs`)

## Download

- [Livewire v0.0.187.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.187/Livewire%20v0.0.187.zip): the full game, for Windows, Linux and macOS.
- [Livewire v0.0.187.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.187/Livewire%20v0.0.187.exe): the Windows game on its own, if you already have the folder.
