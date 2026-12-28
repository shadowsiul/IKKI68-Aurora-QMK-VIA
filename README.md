# IKKI68 Aurora QMK + VIA firmware

QMK firmware with VIA support for the Wuque Studio IKKI68 Aurora, set up as a [QMK userspace](https://docs.qmk.fm/newbs_external_userspace).

## Check your PCB first

This firmware is only for the board with USB ID `706B:0011`, an ATmega32U4 and the `atmel-dfu` bootloader. In Windows Device Manager, look for `VID_706B&PID_0011` under the keyboard's Hardware Ids. If yours differs, don't flash this.

## Files

| Path | What it is |
|---|---|
| `via/ikki68_aurora.json` | VIA definition, in case VIA doesn't detect the board |
| `keyboards/wuque/ikki68_aurora/keymaps/via/` | Keymap source |

## Download

Get `wuque_ikki68_aurora_via.hex` from the [latest release](https://github.com/shadowsiul/IKKI68-Aurora-QMK-VIA/releases/latest). GitHub Actions rebuilds it from the latest QMK `master` on every push. Flashed on a real IKKI68 Aurora on 2026-12-28 and working in basic use.

## Flash

Flashing replaces the current firmware, and holding Esc erases saved settings, so note any custom keymap or macros first.

1. Open the downloaded `.hex` in [QMK Toolkit](https://github.com/qmk/qmk_toolkit/releases) and set the MCU to `ATmega32U4`.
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

## Credits and license

Keymap by wuquestudio, from [the-via/qmk_userspace_via](https://github.com/the-via/qmk_userspace_via). VIA definition from [the-via/keyboards](https://github.com/the-via/keyboards). The firmware and keymap are GPL-2.0-or-later; see `LICENSE`.
