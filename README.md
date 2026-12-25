
A mod that adds a number of quotes to the Inscrutable Eye from Enigmatic Legacy.
# Enigmatic Legacy Addon: Inscrutable Eye Expansion

**Version 2.0.0 — First official release**

A mod that adds a number of quotes to the Inscrutable Eye from Enigmatic Legacy.

## About

This mod adds more triggered dialogue for the Inscrutable Eye in Enigmatic Legacy to enrich gameplay, including but not limited to cross-mod boss encounters, wearing certain curios, performing certain actions, and more.

## Features

- 71 additional quotes for the Inscrutable Eye.
- Every quote has voice audio assembled from clips of the original Inscrutable Eye voice lines and matched to the duration of that quote.
- Uses Enigmatic Legacy's own quote and subtitle system, so the visual presentation matches the original: font, bottom-center placement, color, fade timing, line breaks, and line timing.
- Quotes trigger from a wide range of gameplay events, including equipping certain curios and items, opening containers, key deaths, boss encounters from other mods, and returning to the game.
- Supports multi-part quotes that play as separate quotes in sequence.
- Per-player voice toggle, master switch, and in-game test commands.

## Requirements

- Minecraft 1.20.1
- Forge 47.x (built against Forge 47.3.22)
- Enigmatic Legacy 2.30.1 or newer
- Curios 5.x

Install the add-on on both the client and the server.

## Installation

1. Install Minecraft 1.20.1 with Forge 47.x.
2. Install Enigmatic Legacy 2.30.1 or newer and Curios 5.x.
3. Place `enigmaticeyeaddon-2.0.0.jar` in your `mods` folder.
4. Launch the game.

## Commands

- `/eye sound on` / `/eye sound off` — Turns voice playback for this add-on's quotes on or off. Subtitles continue to display while voice playback is off.
- `/eye enabled true` / `/eye enabled false` — Turns the whole add-on on or off for you. While disabled, it will not trigger, play quotes, or advance progress.
- `/eye test` — Toggles test mode. Entering test mode requires cheat permissions (permission level 2) and Creative mode; entering it again turns it off.
- `/eye play <quote>` — Plays the specified quote. Available in test mode.
- `/eye returnplay` — Simulates a re-login and runs the return-to-game quote flow. Available in test mode.
- `/eye reset` — Resets the add-on's playback records and counters. Available in test mode.
- `/eye deadtime set <count>` — Sets your death counter. Available in test mode.

## Notes

- Voice clips are matched to each quote's duration. Clips are chosen for length, not for the meaning of the original sentences, and a clip may be reused in more than one quote.
- The add-on reuses Enigmatic Legacy's quote and subtitle system and does not modify Enigmatic Legacy's own files.
- Test commands are hidden from players who are not in test mode.

## Credits

Unofficial add-on for Enigmatic Legacy. Not affiliated with or endorsed by Aizistral.

Enigmatic Legacy and its original code and assets are © Aizistral and licensed under the Enigmatic Legacy License, II Edition. Original project: https://github.com/Aizistral-Studios/Enigmatic-Legacy

This add-on contains modified audio clips derived from Enigmatic Legacy's original voice lines. The original voice files were split into clips, loudness-normalized, faded, re-encoded, and reassembled into new voice clips for this add-on.

## License

This add-on is licensed under the GNU General Public License v3.0 or later (GPL-3.0-or-later). See `LICENSE` for the full license text. The corresponding source code is available in this repository and is also included in the release files as `enigmaticeyeaddon-2.0.0-sources.zip`.

## Building from source

See [BUILDING.md](BUILDING.md) for build requirements and instructions.
