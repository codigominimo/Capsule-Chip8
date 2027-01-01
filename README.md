# Capsule-CHIP8

**English** | [Español](README.es.md)

**Turn a CHIP-8 ROM into a single self-contained game that saves itself.**

Capsule-CHIP8 is a CHIP-8 emulator written in Rust that packs a ROM into its own
executable. The result is one file you can copy anywhere: open it, play, close
it, and the next time you continue exactly where you left off. The save lives
inside the executable itself, with no separate save or config files.

| Menu | In game (`Airplane.ch8`) |
| --- | --- |
| ![Game menu with Play, Controls, Reset and Quit](docs/menu.png) | ![The Airplane ROM running](docs/game.png) |

The in-game interface is in Spanish.

## Features

- One executable holds the emulator, the ROM and the save state.
- Full state is saved: registers, RAM, stack, timers and screen.
- Crash-safe writes with two alternating snapshots validated by CRC32.
- Configurable controls, stored in the same file.
- 440 Hz beep for the CHIP-8 sound timer.

## Quick start

You need [Rust](https://rustup.rs). On Linux you also need the X11/Wayland
headers (`minifb`) and the ALSA headers (`rodio`): `libasound2-dev` on
Debian/Ubuntu, `alsa-lib-devel` on Fedora.

```sh
cargo build --release
target/release/capsule-chip8 --pack --rom roms/Airplane.ch8 --out roms/airplane.exe
roms/airplane.exe          # opens the menu
roms/airplane.exe --reset  # resets the save, then opens the menu
```

On Windows the generated game is a GUI application, so no terminal window
appears. `--pack` and the help text still print to the console.

## Controls

| Menu entry | Action |
| --- | --- |
| `JUGAR` (Play) | Continue the saved game |
| `CONTROLES` (Controls) | Remap the keys |
| `REINICIAR` (Reset) | Restore the factory state and play |
| `SALIR` (Quit) | Save and close |

Move with `Up`/`Down` and confirm with `Enter`. `F1` opens the controls screen
from the menu or the game. `Escape` saves and closes.

The default keys are `1234 / qwer / asdf / zxcv`. On the controls screen:

- `Left`/`Right` select one of the 16 CHIP-8 keys.
- Press the key you want to assign (`0-9`, `A-Z`, space, `Tab`, `Shift`, `Ctrl`,
  `Alt`, `F2`-`F12`, punctuation and numpad), or cycle through them with
  `Up`/`Down`. Arrow keys can only be assigned by cycling (`UP`, `DN`, `LT`,
  `RT`).
- If the key was already in use, the two slots swap.
- `F1` or `Enter` saves and goes back. `F1`, `Enter` and `Escape` cannot be
  assigned.

Resetting the game keeps your controls.

## How it works

Windows and Linux do not let a program overwrite its own running file. So the
game starts as a *launcher*: it copies itself to a temporary file, runs that copy
with `--inner <original path>`, and the copy runs the emulator, leaving the
original free to be rewritten. `capsule-chip8` is that same image, so there are
no templates or helper binaries.

The generated game carries an injected `.capsule` section with the `CAPSULE1`
header (version 3), the key map, the ROM and two state snapshots (A/B). The key
map sits at fixed header positions: 16 bytes at offset 36 (one per CHIP-8 key)
and their CRC32 at offset 52.

A checkpoint is taken at the end of every frame, on exit and on `--reset`.
Emulation runs at about 600 instructions per second and the timers at 60 Hz,
driven by elapsed time. Every write goes to a temporary file that atomically
replaces the original, so killing the process mid-write leaves the game intact.
Leftover temporary files are removed at startup.

## Verification

```sh
target/release/capsule-chip8 --pack --rom roms/test.ch8 --out roms/test-capsule.exe
cargo run --release --example selftest -- roms/test-capsule.exe
```

Checks that registers, RAM, stack, timers and screen survive two consecutive
checkpoints and that the executable does not change size.

## Known limitations

- The copy, run and rewrite pattern can trigger antivirus false positives. It is
  inherent to a self-contained executable that saves into itself.
- The PE patcher keeps `VirtualSize` (it must match the next section's virtual
  address) and only changes `SizeOfRawData`.
- A named mutex prevents two instances of the same game at once.
- If there is no audio device, the emulator runs silently.

## License

[MIT](LICENSE)
