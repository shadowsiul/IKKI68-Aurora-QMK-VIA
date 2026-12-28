# IKKI68 Aurora QMK + VIA firmware

QMK firmware with VIA support for the Wuque Studio IKKI68 Aurora, set up as a [QMK userspace](https://docs.qmk.fm/newbs_external_userspace).

## Check your PCB first

This firmware is only for the board with USB ID `706B:0011`, an ATmega32U4 and the `atmel-dfu` bootloader. In Windows Device Manager, look for `VID_706B&PID_0011` under the keyboard's Hardware Ids. If yours differs, don't flash this.

## Files

| Path | What it is |
|---|---|
| `firmware/ikki68_aurora_via_prebuilt.hex` | Prebuilt firmware |
| `via/ikki68_aurora.json` | VIA definition, in case VIA doesn't detect the board |
| `keyboards/wuque/ikki68_aurora/keymaps/via/` | Keymap source |

The prebuilt firmware was compiled from [qmk_firmware `6edd617`](https://github.com/qmk/qmk_firmware/commit/6edd6171afbf32db7149817868f47aadf6259ebe) (2026-12-25) with avr-gcc 7.3.0. It has not been tested on hardware yet.

SHA-256: `f052a4fb1e58cd6ece146412e36e412216670bd64a44b00bd447ba0799da402f`

## Flash

Flashing replaces the current firmware, and holding Esc erases saved settings, so note any custom keymap or macros first.

1. Open the `.hex` in [QMK Toolkit](https://github.com/qmk/qmk_toolkit/releases) and set the MCU to `ATmega32U4`.
2. Unplug the keyboard, then hold Esc while plugging it back in.
3. When an Atmel DFU device appears, click **Flash**.

## Default Fn layer

ANSI layout. Fn is the key between right Alt and right Ctrl.

| Keys | Action |
|---|---|
| Fn + Esc | `` ` `` |
| Fn + number row | F1-F12 |
| Fn + Q / W | Lighting on/off, next effect |
| Fn + E / R | Hue up / down |
| Fn + T / Y | Saturation up / down |
| Fn + U / I | Brightness up / down |
| Fn + PageUp | Bootloader mode |

## Build

With QMK set up, run this from the repo folder:

```
qmk config user.overlay_dir="$(realpath .)"
qmk compile -kb wuque/ikki68_aurora -km via
```

GitHub Actions also builds on every push, using the latest QMK `master`, and posts the result under Releases as `wuque_ikki68_aurora_via.hex`. The prebuilt copy above is attached there too.

## Credits and license

Keymap by wuquestudio, from [the-via/qmk_userspace_via](https://github.com/the-via/qmk_userspace_via). VIA definition from [the-via/keyboards](https://github.com/the-via/keyboards). The firmware and keymap are GPL-2.0-or-later; see `LICENSE`.
