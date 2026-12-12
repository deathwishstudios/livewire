# Livewire v0.0.138

A fix for Transfer a save, from a tester report.

## New in v0.0.138

- **Each version unzips into its own folder.** Unzipping straight into Downloads used to make a "Livewire" folder, then "Livewire (1)" for the next version, and Transfer a save stopped finding the old game. The zip's folder now has the version in its name: **Livewire v0.0.138**.
- **Transfer a save searches nearest first.** When the search started from a whole home folder, a big folder elsewhere could use it up before it reached the old version beside this one. The folders closest to the game are now always searched first, so it finds your old game in "Livewire", "Livewire (1)" and so on.

Everything from v0.0.137 (Port 80, the first town) is in this version too.

## Files

- **[Livewire v0.0.138.zip](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.138/Livewire%20v0.0.138.zip)**: the full game (Windows, Linux, macOS). It unzips into its own "Livewire v0.0.138" folder.
- **[Livewire v0.0.138.exe](https://github.com/deathwishstudios/livewire/raw/main/builds/v0.0.138/Livewire%20v0.0.138.exe)**: the Windows game on its own.

Bringing a save over: unzip beside your old version, then **Load Game → Transfer a save**.
