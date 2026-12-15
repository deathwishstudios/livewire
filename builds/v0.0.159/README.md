# Livewire v0.0.159

Ten more gear stats, stats that keep to their style, Armour, Evasion and Warding Defences, and crafting yards by the banks in Port 80 and the mall.

## New in v0.0.159

- **Ten more stats** gear can roll:
  - **Fire rate** (ranged weapons fire again sooner; a wand uses cast speed) and **melee reach** (slashes and jabs reach further).
  - **Faster lock-on** and **extra lock-on targets** (not on the Vector Gauntlet, which always locks one).
  - **Faster shots and spells**, **bigger spell area** (rings and splashes), and a **chance for a spell to cost no script-chips**.
  - **Leech** (a share of the damage you deal comes back as Bandwidth), **thorns** (a melee attacker close by takes damage back) and a **chance to stun** what you hit.
  - **Attack speed is now melee attack speed.** A ranged weapon you already had with attack speed now has fire rate instead. Mesh gloves' built-in stat is fire rate.
- **Stats keep to their style.** Gear built for one style (a weapon, or Chassis, Mesh or Vestments armour) rolls another style's stats about 20 times less often. Weapons can now roll any style's power and speed, so a hybrid piece is possible but rare. Stats every style uses, and the Defences, roll as often anywhere.
- **Your three Defences work differently** (numbers to be tuned later):
  - **Melee Defence is Armour.** It takes Armour / (Armour + 25 x the hit) off a melee hit, at most 75%: it stops small hits much better than big ones.
  - **Ranged Defence is Evasion.** Each point is a 0.5% chance (at most 75%) to dodge a ranged hit whole. The chance is counted up from hit to hit, so with 50% exactly every other hit misses: no long runs of bad luck.
  - **Magic Defence is Warding.** Each point adds 1 to your Buffer shield.
  - Below zero, each Defence still adds damage as before. Enemies' Defences are unchanged. The Equipment tab's total row shows what each of yours does.
- **Crafting yards by the banks.** Port 80 and the Neighbourhood's mall each have a crafting yard by The Repository: a smelter, an anvil, a hobby bench, a grill and a transformer box in a row on a lit wireframe floor. In Port 80 it's on the bank's high ledge, past its door; at the mall, out on the car park in front of the bank's branch.

## Download

- [Livewire v0.0.159.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.159/Livewire%20v0.0.159.zip): the full game, for Windows, Linux and macOS.
- [Livewire v0.0.159.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.159/Livewire%20v0.0.159.exe): the Windows game on its own, if you already have the folder.
