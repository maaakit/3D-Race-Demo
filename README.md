# A8 3D Race Demo

Ready-to-flash RP2040 firmware for the **A8PicoCart / A8 3D Race Demo** cartridge for Atari 8-bit XL/XE computers.

A8 3D Race Demo turns an A8PicoCart-compatible cartridge into a self-contained 3D racing game. Insert the cartridge, wait for the start lights, and race against AI opponents on three selectable stages. The cartridge handles the Atari bus emulation, 3D rendering, and POKEY audio synthesis on its RP2040 — no disk or file loading is required.

<p align="center">
  <img src="images/start-grid.png" alt="Starting grid" width="32%">
  <img src="images/racing.png" alt="Racing with opponents" width="32%">
  <img src="images/crossing-line.png" alt="Crossing the start/finish line" width="32%">
</p>

## Download and installation

1. Download the latest firmware file, `A8Pico3DRaceDemo-vX.Y.Z.uf2`, from the [latest release](https://github.com/maaakit/3D-Race-Demo/releases/latest). Optionally verify it with the attached `SHA256SUMS.txt`.
2. Hold the **BOOTSEL** button on the Pico clone while connecting the cartridge to USB.
3. Copy the `.uf2` file to the `RPI-RP2` drive. The cartridge restarts automatically when copying finishes.
4. **Disconnect USB before inserting the cartridge into the Atari.** The race demo starts automatically.

A new firmware version can be flashed the same way; no Atari-side software or loader is needed.

## Controls

| Action | Control |
| --- | --- |
| Accelerate | Joystick **Up** or `W` |
| Brake / reverse | Joystick **Down** or `S` |
| Steer left / right | Joystick **Left** / **Right** or `A` / `D` |
| Restart race | **START** at any time; `Enter` or `R` after finish, time-out, or crash |
| Select next stage | **SELECT** |

The fire button and `OPTION` are not used by the current race demo.

## On-screen indicators

- **Top left:** laps remaining (one digit; values above 9 are shown as `9`).
- **Top center:** current speed in km/h on a three-digit display (values above 999 are shown as `999`).
- **Top right:** current race position (one digit; positions above 9 are shown as `9`).
- **Left panel during the start sequence:** four-lamp start signal — three red lamps illuminate in sequence, followed by green. The panel disappears once the start sequence completes.

The current HUD does not display a race timer, gear indicator, or minimap.

## Current features

- Built-in race game that starts automatically when the cartridge is connected to an Atari.
- Pseudo-3D racing rendered with a custom GTIA Mode 10 + PMG renderer.
- Three selectable stages with different layouts and lap counts (3, 4, or 5 laps).
- AI opponents, traction and off-road handling, skidding, suspensions, and scenery/opponent collisions.
- POKEY audio: engine sound, tyre skid, collisions, passing-car tones, start-light tones, lap beeps, and a finish jingle.
- Start-light sequence, lap counter, race position, and speedometer HUD.
- Automatic braking and finish camera after crossing the line on the final lap.

## Graphics mode

The game uses **GTIA Mode 10** with **Player/Missile Graphics (PMG) corrections** and per-scanline DLI palette updates.

| Property | Specification |
| --- | --- |
| Logical resolution | **160 × 216** color pixels |
| Display output (PAL) | **320 × 216** hi-res dots (two dots per logical pixel) |
| Base playfield | 80 four-bit color cells per scanline; each cell covers two logical pixels |
| Colors per scanline | up to **8 distinct GTIA colors** from nine color registers; `COLPM0` is reserved as fixed black for the frame |
| Colors on screen | up to **128 canonical GTIA color codes**, with palette changes on every scanline via DLI |
| PMG corrections | four players (8-pixel window) and four missiles (2-pixel window); three programmable PMG colors (`COLPM1..3`) |
| Frame resources | 8,640 B encoded image (40 B × 216 lines), 1,280 B PMG, 4 KB DLI buffer |

Graphics-mode limitations:

- GTIA Mode 10 encodes colors in pairs of adjacent logical pixels. When the two pixels have different colors, one of them must be supplied by a PMG overlay.
- The limit of 8 colors per scanline is necessary but not sufficient for exact output: the colors must be coverable by the available PMG color slots, player/missile masks, horizontal positions, and the per-scanline DLI cycle budget.
- Each PMG channel has one horizontal position per scanline; players cover an 8-pixel window and missiles a 2-pixel window. Lines with many alternating colors cannot always be reproduced exactly.
- If a line cannot be scheduled within the DLI budget, the planner may fall back to a no-PMG line or an approximate frame instead of exact pixels. The renderer is designed for the game's scenes rather than as a lossless general-purpose image converter.
- Palette and PMG position changes are generated as a 6502 DLI program limited to 4 KB and a fixed per-line cycle budget, so dense color and position changes must be traded off against each other.
- Game scenes use a curated subset of the 128 GTIA colors; the full range is a capability of the graphics mode, not a claim that every frame contains that many colors.

## Requirements and safety

- A compatible **purple RP2040 Pico clone** with **16 MB flash** and a BOOTSEL button, mounted on an A8PicoCart-compatible cartridge PCB.
- An Atari 8-bit XL/XE computer and an Atari joystick (keyboard control is also available).
- The official green Raspberry Pi Pico is **not supported**: its pin functions differ and attempting to use it may damage the Pico and/or the Atari.
- Always disconnect the cartridge from USB before inserting it into the Atari. Connecting USB while the cartridge is plugged into an Atari may damage the computer and/or the PC.
- If your PCB has the optional reset button, pressing it resets the cartridge. Press the Atari reset button afterwards to restart the demo.

## Notes and current limitations

- The cartridge starts the race demo in Atari mode; there is currently no Atari file browser, ATR disk handling, or CAR/XEX launching.
- The firmware included here is the A8 3D Race Demo build. Firmware updates are published through this repository's Releases and documented in [CHANGELOG.md](CHANGELOG.md).

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for the full release history.

### v0.1.0 — Initial release (2026-12-31)

Initial release of the A8 3D Race Demo firmware:

- Built-in 3D race demo with start lights, three selectable stages, AI opponents, lap/position indicators, and a speedometer.
- GTIA Mode 10 + PMG renderer with per-scanline DLI palette updates: 160×216 logical resolution, up to 8 colors per scanline, and up to 128 colors on screen.
- POKEY audio: engine sound, tyre skid, collisions, passing-car tones, start-light tones, lap beeps, and a finish jingle.

## Credits and inspiration

A8 3D Race Demo is inspired by and builds on [A8PicoCart](https://github.com/robinhedwards/A8PicoCart), an open-hardware cartridge project for Atari 8-bit computers created by **Robin Edwards** (`electrotrains` on AtariAge). The original A8PicoCart hardware design, boot ROM, and firmware by Robin Edwards form the foundation of this project; the PCB designs, 3D-printable case files, and original documentation are available in the [A8PicoCart repository](https://github.com/robinhedwards/A8PicoCart).
