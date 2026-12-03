# California Games browser playtest

**[Play California Games](https://mysticalg.github.io/california-games-web-playtest/)**

JavaScript conversion of the Atari Lynx game, version 0.2. Includes BMX, Surfing, Half Pipe and Footbag for one player.

## Controls

- Arrow keys: directions
- Z / Space: A; X: B; Enter: continue; O: half-pipe zoom
- P: pause; Escape: event menu
- Click the screen to resume after changing windows. Enable audio with the Sound button.
- Event-specific instructions appear below the screen. Touch controls appear on small screens.

## Accuracy and validation

The original cartridge program is translated ahead of time into low-level JavaScript. There is no runtime opcode-fetch/decode CPU interpreter or WebAssembly binary. The build includes original program data and artwork.

Recorded reference tests passed 28 gameplay-state checkpoints across four events and 21 exact framebuffer checkpoints across BMX, Half Pipe and Footbag. Long smoke runs reached the original high-score screen in all four events. These checks do not prove every possible game state. Surfing timer phase and sound synthesis are approximate. ComLynx multiplayer is unsupported; physical controllers and iOS Safari remain untested.

## Credits

Original game and artwork: Epyx / Atari, 1989. No rights to the original game or artwork are claimed. Lynx implementation guidance and offline reference: [Handy / libretro](https://github.com/libretro/libretro-handy). See [NOTICE.txt](NOTICE.txt).

[Buy me a coffee](https://buymeacoffee.com/dhooksterm)

Donate with crypto — Solana (SOL): `G7UcLGoFL8fMuJk1D2eHBCtX8sLYedLZygg4kmK9Kwuw`
