<!-- markdownlint-disable-next-line MD041 -->

[![Build Firmware](https://github.com/MBMR3DWorks/ender3-v3-se-klipper-with-display/actions/workflows/build-firmware.yaml/badge.svg)](https://github.com/MBMR3DWorks/ender3-v3-se-klipper-with-display/actions/workflows/build-firmware.yaml)

**English** | [Español](README_ES.md) | [Changelog](MODIFICACIONES.md)

# Ender 3 V3 SE Klipper with Stock Display — MBMR 3D Works

> [!NOTE]
> **Maintained by [MBMR 3D Works](https://github.com/MBMR3DWorks)** as an active fork of [jpcurti/ender3-v3-se-klipper-with-display](https://github.com/jpcurti/ender3-v3-se-klipper-with-display).
> All credit for the original Klipper stock display integration goes to **jpcurti**, **odwdinc**, **E4ST2W3ST**, **0xD34D**, and the **Klipper** team (see [Related projects and credits](#related-projects-and-credits)).

This modified [Klipper](https://www.klipper3d.org/) firmware supports the original **Creality Ender 3 V3 SE** display (`TJC3224T132_011N_P04`) without any hardware modification by combining [E4ST2W3ST's serial bridge](https://github.com/Klipper3d/klipper/commit/6469418d73be6743a7130b50fdb5a57d311435ca) with [jpcurti's display interface](https://github.com/jpcurti/E3V3SE_display_klipper) and PRTouch support from [0xD34D](https://github.com/0xD34D/klipper_ender3_v3_se).

![Demonstration image](e3v3se_docs/images/display_e3v3se_klipper.gif)

## Tested Hardware

| Component | Tested configuration |
|---|---|
| Printer | Creality Ender 3 V3 SE (2023) |
| Mainboard | `CR4NS200320C13` (GD32F303 / STM32F103 compatible, CH340 USB-serial) |
| Display | `TJC3224T132_011N_P04` running Creality firmware **1.0.6** |
| Host | Debian Linux host with Klipper + Moonraker + Mainsail (KIAUH) |

## What's improved in this fork

See [MODIFICACIONES.md](MODIFICACIONES.md) for the full technical breakdown:

- **Motion menu implemented on screen (`Control > Motion`):**
  - **Max Speed:** adjust runtime `max_velocity` (XY), `max_z_velocity` (Z), and `max_e_velocity` (E).
  - **Max Acceleration:** adjust runtime `max_accel` (XY), `max_z_accel` (Z), `max_e_accel` (E), and `minimum_cruise_ratio`.
  - **Max Corner (Square Corner Velocity):** inline editor using `SET_VELOCITY_LIMIT SQUARE_CORNER_VELOCITY=...`.
  - **Rotation Distance (Steps-per-mm):** live adjustment of extruder `rotation_distance` via `SET_EXTRUDER_ROTATION_DISTANCE` (changes take effect immediately for the current session; edit `printer.cfg` to persist across restarts) and readout of X/Y/Z `rotation_distance` + equivalent `steps/mm`.
- **Tune & Temperature menu fixes:**
  - Fixed `Tune` menu so **Nozzle Temp**, **Bed Temp**, **Fan Speed**, **Print Speed**, and **Z-Offset** all open, edit, and send G-code (`M104`, `M140`, `M106`/`M107`, `M220`) properly.
  - Enabled part-cooling fan control (`HAS_FAN` auto-detected from `[fan]`), implemented `HMI_FanSpeed`, and fixed `Cooldown` / `Preheat TPU` and heater `max_temp` limits read from `printer.cfg`.
- **Display UX & stability tweaks:** disabled forced screen dimming (`display_dim_timeout = 0`), fixed *Confirm* popup return target while printing, live `M117` status header during prints, and fixed `220x220x250` bed size info.
- **PRTouch & MCU fixes:** fixed `PRTOUCH_PROBE_ZOFFSET` tuple/offset bug in `prtouch.py` and added defensive USART2 IRQ guards in `serial_bridge.c`.
- **Ready-to-use example configs:** `printer.cfg` and `macros.cfg` in [`config/ejemplo-ender3-v3-se-mbmr/`](config/ejemplo-ender3-v3-se-mbmr/).

## Installation

### Building from source

Clone this repository and configure the firmware build with `make menuconfig`:

```sh
git clone https://github.com/MBMR3DWorks/ender3-v3-se-klipper-with-display
cd ender3-v3-se-klipper-with-display
make menuconfig
```

Enable the serial bridge for **USART2** and select the parameters for your Ender 3 V3 SE mainboard:

![Klipper menuconfig serial bridge](e3v3se_docs/images/klipper_make_menuconfig_serial_bridge.png)

- **Mainboard `CR4NS200320C13` (STM32F103 / GD32F303 clone):**
  - Enable extra low-level configuration options: **Enabled**
  - Micro-controller Architecture: `STMicroelectronics STM32`
  - Processor model: `STM32F103`
  - Disable SWD at startup (for GigaDevice stm32f103 clones): **Enabled** (if your board has a GD chip)
  - Bootloader offset: `28KiB bootloader`
  - Clock Reference: `8 MHz crystal`
  - Communication interface: `Serial (on USART1 PA10/PA9)` (`115200` baud)
  - Enable serial bridge: **Enabled** -> **USART2** enabled
  - Optimize stepper code for 'step on both edges': **Disabled**

> [!IMPORTANT]
> **Newer motherboard revision (`CR4NS200320C14`):**
> You can check your revision on the display under `Control > Info` (`Hardware version`). If it says `CR4NS200320C14`, use:
> - Processor model: `STM32F401`
> - Bootloader offset: `64KB bootloader`
> - When flashing, place the `.bin` inside a folder named `STM32F4_UPDATE` on the SD card instead of the root directory.

Build the firmware binary:

```sh
make clean && make
```

Copy `out/klipper.bin` to a FAT32-formatted SD card (4096-byte clusters) and flash it into the printer.

> [!IMPORTANT]
> - Use a filename with at least 3 characters that is **different from the last flashed binary** (e.g. `kv1.bin`, `kv2.bin`), otherwise Creality's bootloader ignores it.
> - Power off the printer and **unplug the USB-C cable** before inserting the SD card to flash.
> - Verify in `klippy.log` (`Loaded MCU ...`) that the build timestamp matches your newly compiled firmware.

### Display firmware (1.0.6)

This project requires **Creality E3V3SE display firmware 1.0.6** (`TJC_SET/tjc.tft` from the official Creality package `Ender-3 V3 SE_HWCR4NS200320C13_SWV1.0.6_GD303` on [Creality's download center](https://www.creality.com/pages/download-ender-3-v3-se)). Proprietary Creality files are not included in this repository.

To flash the display:
1. Format a microSD card as **FAT32** (4096-byte clusters).
2. Copy the entire `TJC_SET` folder (containing `tjc.tft`) to the root of the microSD card.
3. With the printer powered off, insert the microSD card into the **display's own microSD slot** (not the mainboard slot).
4. Power on the printer and wait until the display shows the update completed.
5. Power off, remove the microSD card, and power back on.

## Configuration

Add `[e3v3se_display]` to your `printer.cfg` (available languages include `english`, `spanish`, `portuguese`, `german`, `french`, `italian`, `russian`, `turkish`, `chinese`, `japanese`, `korean`):

```ini
[e3v3se_display]
language: english
logging: False
```

A complete, tested example setup (`printer.cfg` and `macros.cfg`) is available in [`config/ejemplo-ender3-v3-se-mbmr/`](config/ejemplo-ender3-v3-se-mbmr/). Before using it, update `[mcu] serial:` (check `ls -l /dev/serial/by-id/`), `[virtual_sdcard] path:`, and run your own PID, `z_offset`, and bed mesh calibration.

### Custom macros

The **Misc** menu lists custom Klipper macros defined in `printer.cfg` using `[e3v3se_display MACRO<N>]`:

| Property | Data type | Required | Description |
|---|---|---|---|
| `label` | Text | Yes | Text displayed on screen |
| `icon` | Integer | No | Internal firmware icon ID (defaults to `14`, file icon) |
| `gcode` | Text | Yes | G-code executed when selected (e.g. `G28`) |

Example:

```ini
[e3v3se_display MACRO1]
gcode: G28
label: Home All
icon: 14

[e3v3se_display MACRO2]
gcode: LOAD_FILAMENT
label: Load filament
icon: 14
```

To browse all internal icons, run `ENDER_SE_DISPLAY_ICON_FINDER` from the Klipper console and rotate the knob.

## Supported features

| Feature | Status | Notes |
|---|---|---|
| Print file & preview | &check; | Shows metadata (time, filament, layer height) |
| Tune print | &check; | Print speed (`M220`), Nozzle/Bed temp, Fan speed, Z-offset |
| Pause / continue / stop print | &check; | With confirmation dialog |
| Move Axis & Home Axis | &check; | X, Y, Z, E (cold extrusion protection) |
| Set Z offset | &check; | Live adjust in `Prepare` and `Tune` |
| Disable steppers | &check; | `M84` |
| Preheat PLA / TPU & Cooldown | &check; | Heaters + fan off on cooldown |
| Set nozzle / bed / fan speed | &check; | Runtime `M104`, `M140`, `M106`/`M107` |
| Set max speed | &check; | XY (`SET_VELOCITY_LIMIT`), Z & E runtime limits |
| Set max acceleration | &check; | XY (`SET_VELOCITY_LIMIT`), Z, E & `minimum_cruise_ratio` |
| Set max corner (SCV) | &check; | `SET_VELOCITY_LIMIT SQUARE_CORNER_VELOCITY` |
| Set steps per-mm / Rotation Dist. | &check; | Live E `rotation_distance`; X/Y/Z readout (Klipper uses `printer.cfg` for axes) |
| Manual probe popup | &check; | Interactive step sizes (`1.0`, `0.1`, `0.05`) |
| Custom macros menu (`Misc`) | &check; | Configurable via `[e3v3se_display MACROn]` |

> [!NOTE]
> Motion limits and extruder `rotation_distance` changed from the display apply **at runtime** (until Klipper restarts), matching Klipper's architecture. Update `printer.cfg` to make tuned values permanent.

## Related projects and credits

- **[jpcurti](https://github.com/jpcurti)**: base projects [ender3-v3-se-klipper-with-display](https://github.com/jpcurti/ender3-v3-se-klipper-with-display) and [E3V3SE_display_klipper](https://github.com/jpcurti/E3V3SE_display_klipper).
- **[odwdinc](https://github.com/odwdinc)**: [DWIN_T5UIC1_LCD](https://github.com/odwdinc/DWIN_T5UIC1_LCD), on which the display interface architecture is heavily based.
- **[E4ST2W3ST](https://github.com/Klipper3d/klipper/commit/6469418d73be6743a7130b50fdb5a57d311435ca)**: proposed the MCU USART serial bridge that makes stock screen communication possible without hardware mods.
- **[0xD34D](https://github.com/0xD34D/klipper_ender3_v3_se)**: Ender 3 V3 SE Klipper config and PRTouch support.
- **[Klipper](https://www.klipper3d.org/)**: Kevin O'Connor and contributors.
- **[MBMR 3D Works](https://github.com/MBMR3DWorks)**: hardware testing, bug fixes, Motion/Tune/FanSpeed screen implementations, and bilingual documentation.

## FAQ

### Printer is not flashing the `.bin` from SD card

Check that your SD card is formatted as **FAT32** (4096-byte clusters), has only one `.bin` file with a name of at least 3 characters **different from the previous flash**, and that USB-C is unplugged before powering on. Verify the compiled date in `klippy.log` (`Loaded MCU ...`).

### After installing, my display shows garbled text or stops responding

Ensure the display itself is running **E3V3SE display firmware 1.0.6** (see [Display firmware (1.0.6)](#display-firmware-106)).

### Where to report bugs in this fork?

Open an issue at [MBMR3DWorks/ender3-v3-se-klipper-with-display/issues](https://github.com/MBMR3DWorks/ender3-v3-se-klipper-with-display/issues).

## License

GNU GPLv3, same as Klipper and the upstream project. See [COPYING](COPYING).
