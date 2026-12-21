
Build your own little dumpster fire with this PCB, which can be an SAO or wearable illuminated pin. Shared at 40C3 in Hamburg, Germany. Chips come pre-programmed, but feel free to modify them! Programmable with one wire (PD1/SWIO), plus GND and 3.3V, using a WCH-LinkE or USP ISP programmer. One of the LEDs connects to the same pin as the programmer, so to avoid interference, add a multi-second delay before the pattern starts so the code can flash first (included in the flicker demo code in this repo). 

<img width="607" height="730" alt="Screenshot 2026-12-20 at 12 43 56 AM" src="https://github.com/user-attachments/assets/74ad88fb-282a-4dfd-87a7-ef7515fb04f1" />

<img width="654" height="730" alt="IMG_8162" src="https://github.com/user-attachments/assets/5e7fa5f7-b027-44d7-b255-f5e3de074445" />

This repo contains the fire-flicker firmware for a tiny dumpster with three side-by-side ember LEDs,
driven by a CH32V003J4M6 (SOP8) and powered by a CR2032 coin cell. The fire
looks alive while the summed LED brightness stays hard-capped: **two LEDs can
never be bright in the same frame**, by construction.

Builds and flashes on **macOS, Linux and Windows**. The same flicker code also
runs on your computer as a simulator, so you can preview and power-check
changes before flashing.

## Contents

- [Repo layout](#repo-layout)
- [Hardware](#hardware)
- [Quick start](#quick-start)
- [1. Install the tools](#1-install-the-tools)
- [2. Set up the WCH-LinkE programmer](#2-set-up-the-wch-linke-programmer)
- [3. Build](#3-build)
- [4. Flash](#4-flash)
- [Simulator](#simulator)
- [How the flicker works](#how-the-flicker-works)
- [Tuning](#tuning)
- [Troubleshooting](#troubleshooting)
- [Publishing this repo](#publishing-this-repo)
- [License](#license)

## Repo layout

| Path | What it is |
|---|---|
| `dumpster_fire.c` | Firmware entry point: clocks, PWM timers, pins, sleep, programming window |
| `flicker.c`, `flicker.h` | Hardware-independent flicker engine. All tuning `#define`s live in `flicker.h` |
| `funconfig.h` | ch32v003fun SDK configuration (clock source, no printf) |
| `sim/sim.c` | Host simulator that runs the exact same `flicker.c` |
| `Makefile` | Build, flash, simulator and clean targets for all three OSes |
| `flash.sh` | Retry-until-attached flasher for macOS and Linux |
| `flash.cmd`, `flash.ps1` | Retry-until-attached flasher for Windows |
| `ch32v003fun/` | The [ch32v003fun](https://github.com/cnlohr/ch32v003fun) SDK, pinned to commit `ea8b515`. Fetched automatically on first build if missing |

## Hardware

**MCU:** CH32V003J4M6, SOP8. **Power:** one CR2032.
**Programmer:** WCH-LinkE (in RISC-V mode, see [Troubleshooting](#troubleshooting)).

### LED pins

| LED | Package pin | GPIO | PWM source |
|---|---|---|---|
| LED0 | 1 | PD6 | TIM2_CH3 (TIM2 full remap) |
| LED1 | 3 | PA2 | TIM1_CH2N (standalone) |
| LED2 | 7 | PC4 | TIM1_CH4 |

Pin 1 also bonds PA1. Pin 8 carries SWIO (PD1), shared with PD4 and PD5. The
firmware leaves PA1, PD1, PD4 and PD5 unconfigured.

By default the pins **source** current (LED from pin to GND through a
resistor). If your LEDs go from VDD to the pin instead, set
`LED_ACTIVE_LOW 1` in `dumpster_fire.c`.

### Programmer wiring

| WCH-LinkE | CH32V003J4M6 |
|---|---|
| SWDIO | Pin 8 (PD1 / SWIO) |
| GND | Pin 2 (VSS) |
| 3V3 | Pin 4 (VDD), **only with the coin cell removed** |

You can flash with the board running from its own CR2032 and just SWDIO + GND
connected. If you power the board from the WCH-LinkE's 3V3 instead, **take the
coin cell out first**. A CR2032 is not rechargeable, and pushing current back
into it is a safety hazard.

## Quick start

```sh
git clone --recursive https://github.com/Drc3p0/dumpster-fire.git
cd dumpster-fire
make            # builds dumpster_fire.bin / .hex
./flash.sh      # macOS / Linux   (Windows: flash.cmd), then power-cycle the board
```

Forgot `--recursive`? No problem: `make` fetches the SDK by itself.

## 1. Install the tools

You need **git**, **GNU make**, a **RISC-V gcc** (for the firmware) and, for
the simulator, a normal **host gcc/clang**. macOS and Linux also need
**libusb** so `minichlink` (the flashing tool) can be built from source.

### macOS

```sh
xcode-select --install                          # git, make, clang (host compiler)
brew install riscv64-elf-gcc libusb pkgconf     # firmware compiler + minichlink deps
```

Needs [Homebrew](https://brew.sh).

### Linux (Debian / Ubuntu)

```sh
sudo apt install git make build-essential gcc-riscv64-unknown-elf libnewlib-dev \
                 libusb-1.0-0-dev libudev-dev
```

Other distros: install a bare-metal RISC-V gcc (`riscv64-unknown-elf-gcc`,
`riscv64-elf-gcc`, `riscv-none-elf-gcc` or similar; the SDK detects the common
names), plus your distro's libusb-1.0 and libudev development packages.

### Windows

1. Install [Git for Windows](https://git-scm.com/download/win).
2. Clone this repo **with `--recursive`** (see [Quick start](#quick-start)),
   or run `git submodule update --init` inside it, so the SDK is present.
3. From the repo folder, run the SDK's installer. It installs the xPack
   `riscv-none-elf-gcc` toolchain and GNU make, and adds both to your PATH:

   ```bat
   powershell -ExecutionPolicy Bypass -File ch32v003fun\misc\install_xpack_gcc.ps1
   ```

   Open a new terminal afterwards so the PATH change takes effect.
4. Optional, for the simulator only: a host gcc such as
   [w64devkit](https://github.com/skeeto/w64devkit) or
   [MSYS2](https://www.msys2.org/) (MinGW-w64 gcc), on your PATH as `gcc`.

Windows uses the prebuilt `minichlink.exe` that ships with the SDK, so no
libusb install is needed.

## 2. Set up the WCH-LinkE programmer

- **macOS:** nothing extra after installing libusb.
- **Linux:** install the udev rules so you can flash without `sudo`, and make
  sure your user is in the `plugdev` group:

  ```sh
  sudo make -C ch32v003fun/minichlink install_udev_rules
  sudo usermod -aG plugdev "$USER"     # then log out and back in
  ```

- **Windows:** minichlink needs a WinUSB driver on the WCH-LinkE. Either use
  [Zadig](https://zadig.akeo.ie/) to install **WinUSB** on the WCH-Link's
  **interface 1**, or right-click **Install** on the `.inf` driver in
  `ch32v003fun\misc\drivers_for_WCH-LinkE\`. Once switched to WinUSB, WCH's
  own Windows tools stop working with the programmer until you reinstall
  their driver. See the
  [minichlink README](https://github.com/cnlohr/ch32v003fun/blob/master/minichlink/README.md)
  for details.

## 3. Build

```sh
make
```

Produces `dumpster_fire.bin` (raw flash image) and `dumpster_fire.hex`. The
first run also clones the ch32v003fun SDK into `ch32v003fun/` at the pinned
commit, if it isn't already there. Expect roughly 2.5 KB of the 16 KB flash.

| Command | Does |
|---|---|
| `make` | Build the firmware |
| `make flash` | Build and make **one** flash attempt |
| `make minichlink` | Build only the flashing tool (macOS / Linux) |
| `make stats` | Simulator: long-run power statistics |
| `make watch` | Simulator: live preview in the terminal |
| `make clean` | Delete build output |
| `make unbrick` | Erase a stuck chip (see [Troubleshooting](#troubleshooting)) |

## 4. Flash

Once the animation is running (750 kHz clock, sleeping between frames), the
programmer can't attach reliably. So the firmware does nothing for **1.5 s
after every power-up**, and the flash scripts keep retrying until one attempt
lands in that window:

| OS | Run |
|---|---|
| macOS / Linux | `./flash.sh` |
| Windows | `flash.cmd` (double-click, or run it from a terminal) |

Then **power-cycle the board** (pull and reinsert the coin cell, or toggle the
power switch). The script prints `Flashed.` when it gets through. Press
Ctrl-C to give up.

Both scripts build everything they need first, so they work on a fresh clone.

## Simulator

The simulator compiles the exact `flicker.c` that runs on the chip.

```sh
make stats                 # power statistics over 4 M frames (~28 h of runtime)
make watch                 # live ANSI preview, Ctrl-C to quit
./sim/sim --trace 1000     # CSV: frame,duty0,duty1,duty2,dom   (Windows: sim\sim.exe)
./sim/sim --js 1000        # the same frames as a JavaScript array
```

`make watch` needs a terminal with 24-bit colour: macOS Terminal or iTerm2,
any modern Linux terminal, or Windows Terminal.

The battery estimate in `make stats` uses `LED_FULL_MA` (current of one LED
at 100 % duty, 2.0 mA by default) and `MCU_MA` (0.45 mA, an estimate) at the
top of `sim/sim.c`. Set `LED_FULL_MA` from your resistor values and measure
the real board current for a trustworthy number. With the defaults,
`make stats` reports:

| Metric | Value |
|---|---|
| Mean LED current | 0.71 mA |
| Mean total current | 1.16 mA |
| Peak summed level | 300 of 765 (the cap) |
| Frames fully dark | 0 |
| Estimated CR2032 life (225 mAh) | about 194 h (8.1 days) continuous |

## How the flicker works

A wandering total-brightness budget (120 to 290 of a possible 765) is dealt
out across the three embers at every flicker event (0.125 to 0.6 s apart)
with a random profile:

- **Lead flame** (2 in 8): one ember carries most of the budget, flanked by
  two visible supporters.
- **Two-way split** (4 in 8): 0.3 to 0.7 between two embers, the third near
  zero.
- **Three-way smolder** (2 in 8): all three similar.

A bright ember is never alone: whenever one runs hot, the second-brightest is
held at a visible support level. About 25 % of events are a *gust*: the fire
dies down to a single faint survivor ember, then flares back to a full flame.
A hard floor means the fire is never completely dark. Targets jitter every
frame, and levels slew toward them with a fast attack and slower decay.

### Power guarantees

- **Level cap:** the summed pre-gamma level is clamped to 300 of 765 every
  frame, shedding from the dimmer embers first. The simulator confirms the cap
  binds at exactly 300 over 4 M frames.
- **Gamma (about x²):** ember levels map to around 1 % duty, nearly free.
- **Pulse phasing:** the dominant LED's PWM pulse sits at the start of the
  2.9 kHz period and the embers' at the end, so conduction windows don't
  overlap. Peak instantaneous cell current is about one LED, which is kind to
  the CR2032's internal resistance.
- **750 kHz core clock** (24 MHz HSI divided by 32), with WFI sleep between
  40 Hz animation frames.
- **Per-chip random seed** from the chip's unique ID, so several dumpsters
  side by side don't flicker in sync.

## Tuning

Every behaviour knob is a `#define` in `flicker.h`: budget bands, the cap,
attack and decay, event timing, gust odds and levels, minimum glow. After a
change:

1. `make watch` to eyeball it.
2. `make stats` to re-check the power budget (peak level sum must stay at or
   under `FLK_LEVEL_CAP`, and frames fully dark should be 0).
3. Flash.

## Troubleshooting

**Flash script retries forever.**
- Power-cycle the board while it's retrying: the window is only 1.5 s.
- Check SWDIO goes to **pin 8** and GND is shared.
- WCH-LinkE must be in **RISC-V mode**. If its blue light stays on shortly
  after plugging in, it's in ARM mode: hold the **ModeS** button while
  plugging it in to switch. The setting sticks.
- Linux: confirm the udev rules are installed and you're in `plugdev`.
- Windows: confirm the WinUSB driver is installed (see step 2).

**Chip seems stuck and never accepts the programmer.** Remove the coin cell,
power the board from the WCH-LinkE 3V3, and run `make minichlink unbrick` (on Windows:
`ch32v003fun\minichlink\minichlink.exe -u`). Or power-cycle by hand while a
flash script is retrying.

**`make` can't find the RISC-V compiler.** Check that `riscv64-elf-gcc`,
`riscv64-unknown-elf-gcc` or `riscv-none-elf-gcc` runs in your terminal. On
Windows, open a new terminal after running the installer. You can also force
a prefix: `make PREFIX=riscv-none-elf`.

**`make stats` fails with "gcc: not found".** Install a host compiler (see
step 1), or point make at one: `make stats HOSTCC=clang`.

## Publishing this repo

The SDK is a git submodule, not committed files. If you're setting this repo
up from scratch:

```sh
git init -b main
git submodule add https://github.com/cnlohr/ch32v003fun.git ch32v003fun
git -C ch32v003fun checkout ea8b51574c3a09bee56667cc07f9f6cfd9f1f204
git add -A
git commit -m "DumpsterFire firmware"
```

If `ch32v003fun/` already exists from an earlier `make`, `git submodule add`
adopts it in place. To give people a firmware file without a toolchain,
attach `dumpster_fire.hex` and `dumpster_fire.bin` to a GitHub Release rather
than committing them (`.gitignore` already excludes build output).

## License

Firmware, simulator and scripts: [MIT](LICENSE).
The ch32v003fun SDK is separately MIT licensed; see its
[LICENSE](https://github.com/cnlohr/ch32v003fun/blob/master/LICENSE).
