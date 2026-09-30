# Pico dev environment: quick reference

For looking things up rather than remembering them. The ESP32 counterpart is `~/dev/github/esp32-dev/DEV-ENV.md`.

## Where things live

| what | path | version (2026-09-30) |
|---|---|---|
| Pico SDK | `~/dev/pico/pico-sdk` | 2.3.0 (`master`) |
| OpenOCD, built from source | `~/dev/pico/openocd` (binary: `src/openocd`) | `sdk-2.2.0-4` (`rpi-common`) |
| Debug probe firmware | `~/dev/pico/debugprobe` | `debugprobe-v2.3.1-2` |
| Examples | `~/dev/pico/pico-examples` | `sdk-2.3.0` |
| FatFS SD/SPI library | `~/dev/pico/no-OS-FatFS-SD-SPI-RPi-Pico` | `v1.0.8-27` |
| Arm GCC | `/usr/bin/arm-none-eabi-gcc`, from pacman | 16.1.0 |
| Projects (git) | `~/dev/github/pico-dev/<project>/` | |
| Shared code | `pico-dev/common/` (`wifi`, `mqtt`) | |

`~/dev/pico` isn't a git repo. Each directory in it is a separate upstream clone. `picotool` isn't installed. Loading goes through the debug probe.

## The environment step

Just one variable, set inside each build script:

```bash
export PICO_SDK_PATH=$HOME/dev/pico/pico-sdk
```

There's nothing to source. The compiler comes from the system, so it's already on `PATH`. Compare ESP-IDF, which needs `export.sh` for its own toolchain and Python env.

## Per-project scripts

**Build from inside `build/`.** The build scripts run `cmake ..`, so they expect to be run in `build/`. `init_project.sh` sets that up.

| script | does | ESP32 equivalent |
|---|---|---|
| `init_project.sh` | wipes `build/` and copies `wbuild.sh` into it | — (`idf.py fullclean`) |
| `wbuild.sh` | `cmake -DPICO_BOARD=pico_w ..` then `make` | `build.sh` |
| `xbuild.sh` | `cmake ..` (plain Pico, the SDK default) then `make` | — |
| `load_<project>.sh` | OpenOCD over SWD via the CMSIS-DAP probe: `program <elf> verify reset exit` | `flash.sh` |
| `start_minicom.sh` | `minicom -D /dev/ttyACM0 -b 115200`; **exit with Ctrl-A X** | `monitor.sh` (Ctrl-]) |

Typical cycle: `./init_project.sh`, then `cd build`, `./wbuild.sh`, `cd ..`, `./load_<project>.sh`, `./start_minicom.sh`.

## Per-project variations

| project | board / chip | build scripts | notes |
|---|---|---|---|
| gmcount | pico_w / RP2040 | w, x | FatFS |
| rtc | pico_w / RP2040 | w, x | |
| sdsc | pico_w / RP2040 | w, x | FatFS; **no `init_project.sh`** |
| temp-sense | pico_w / RP2040 | w, x | FatFS, onewire, `common/wifi`; load runs **without sudo** |
| wifi | pico_w / RP2040 | w only | `init_project.sh` uses `rm -fr build/*`, so `build/` must already exist |
| wifi2 | **RP2350** (`-DPICO_PLATFORM=rp2350-arm-s`) | w only | load uses `target/rp2350.cfg`; also has `xload_wifi.sh` (see quirks) |

## Hardware and host

- This dev machine is a VirtualBox guest. Pass the debug probe through before anything shows up. The host-side helper is `vbox-usb-attach/vbox-usb-attach.py`:
  - `dbg --vm <name>`: attaches the probe, found by its product string
  - `tty --vm <name>`: attaches a USB serial adapter by a hardcoded UUID that goes stale
  - `list`: lists the host's USB devices
  - `--detach`: reverses an attach
  - It doesn't know about the ESP32 board's CP2102.
- **Serial:** all projects send stdio to the UART, not USB (`pico_enable_stdio_uart 1`, `usb 0`). `/dev/ttyACM0` is the debug probe's UART bridge, not the Pico itself.
- **Permissions:** `/dev/ttyACM0` and the probe's USB node are `root:plugdev`, and the user is in `plugdev`. That's why `temp-sense`'s load script dropped sudo.

## Problems to fix later

Recorded 2026-09-30. Nothing here has been fixed yet.

1. **`wifi2/xload_wifi.sh` looks wrong:** it loads **`wifi/build/main.elf`** (the RP2040 project) with the **rp2350** target config. It looks like a leftover experiment. Don't use it without checking.
2. **Unneeded sudo:** every load script except temp-sense's runs sudo, and so does every `start_minicom.sh`. The plugdev permissions suggest none of them need it. That's inferred and hasn't been tried for minicom.
3. **No real shebang:** the load scripts start with `#~/bin/bash`, not `#!`. That's a comment, so the script runs under whatever shell invokes it. It works from bash.
4. **Absolute paths in CMake:** gmcount, sdsc and temp-sense `add_subdirectory` the FatFS library at `/home/mike/dev/pico/...`. Moving `~/dev/pico` breaks them.
5. **Inconsistent `init_project.sh`:** sdsc has none, and wifi/wifi2 use `rm -fr build/*`, which needs `build/` to exist.

## Known quirks

- **Switching boards in an existing `build/`:** after a `wbuild.sh`, `PICO_BOARD=pico_w` is in `CMakeCache.txt`. An `xbuild.sh` in the same directory probably still builds for pico_w, because cmake keeps cached values when no `-D` overrides them. That hasn't been tested. Run `init_project.sh` first to be sure.
- **Commented-out alternatives** (other ELFs, `ttyUSB0`, `pico2_w`, `rp2040.cfg`) are scattered through the scripts. The live line is the uncommented one.

## Handy by hand

```bash
arm-none-eabi-gcc --version
grep -E 'PICO_BOARD:|PICO_PLATFORM:' build/CMakeCache.txt   # what build/ is configured for
fuser -v /dev/ttyACM0                                        # who holds the serial port
~/dev/pico/openocd/src/openocd -s tcl \
  -f ~/dev/pico/openocd/tcl/interface/cmsis-dap.cfg \
  -f ~/dev/pico/openocd/tcl/target/rp2040.cfg \
  -c "adapter speed 5000" -c "init; reset; exit"            # reset the target without reloading
```
