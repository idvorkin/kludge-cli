# kludge-cli

Remap keys on a Royal Kludge (RK) keyboard from the command line. No browser, no Windows VM.

RK's configuration software only runs on Windows. [Kludge Knight](https://github.com/vinc3m1/kludgeknight)
reverse-engineered the remap protocol and does it in Chrome over WebHID. `kludge-cli` is a small Python port of
Kludge Knight's remap path, so you can script it: `rkkb map m1=esc --write`.

## Status

- **Tested on the RK S70 split, on macOS.** It ships under two USB product IDs, and both work:

  | PID | Kludge Knight's name |
  |---|---|
  | `0x00D7` | RK SPLIT70 three-mode |
  | `0x0220` | RK-S70 Keyboard |

  The `0x0220` board names itself "Bluetooth Keyboard" in `rkkb list` even when it's wired by USB: that's a generic
  product string, not the connection.

  The two layouts have the same 74 keys in the same slots, including the M1–M5 macro column, so the same keymap
  file works on either. Only the factory defaults of M3 and M5 differ.
- **Byte-verified:** the encoder reproduces USB captures of RK's own Windows software writing to an S70 (`0x00D7`),
  in both the factory keymap and the macro keys set to media keys (`test_rkkb.py`).
- Other RK models with a Kludge Knight layout should work in principle, but they are untested. Try a dry run
  first, and keep `rkkb reset --write` handy.
- **Remapping only.** No macros (RK's macro protocol hasn't been reverse-engineered) and no lighting.

## Install

```bash
uv tool install git+https://github.com/idvorkin/kludge-cli
```

## Use

Connect the keyboard **by USB cable**. If it has a mode switch, set it to wired. Bluetooth and 2.4 GHz
receivers don't expose the remap interface.

```bash
rkkb list                      # RK keyboards with the remap interface
rkkb keys                      # every key: slot, label, factory code, your override
rkkb map m1=esc m2=f13         # dry run: print the 9 reports, send nothing
rkkb map m1=esc m2=f13 --write # send them
rkkb reset --write             # factory keymap
```

To keep a keymap in git, write it as a TOML file and apply it. `apply` starts from the factory keymap, so
the file is the whole truth; `configs/igor-mac.toml` is an example:

```bash
rkkb apply configs/igor-mac.toml --write
```

Keys are named by their label in RK's layout (`esc`, `a`, `capslock`, …), by `slot:N`, or, on keyboards with a
macro column, `m1`…`m5` (the leftmost column, top to bottom).

Targets:

| Form | Example | Notes |
|---|---|---|
| a key | `esc`, `f13`, `pagedown` | F13–F24 are handy for binding in other tools |
| modifiers + key | `cmd+c`, `rctrl+pagedown` | `ctrl shift alt/opt cmd/win`, and right-side `rctrl rshift ralt/ropt rcmd/rwin` |
| modifiers alone | `rcmd+ropt` | held for as long as the key is held: good for push-to-talk |
| raw firmware code | `0x6800` | see Kludge Knight's notes on the encoding |

In the keyboard's Mac mode (Fn+S on the S70), Win is sent as ⌘ and Alt as ⌥.

**The firmware can't be read, only written.** Every write sends the whole keymap: RK's defaults plus your
overrides, which are remembered in `~/.config/rkkb/<PID>.json`. Changes made with another tool get
overwritten by the next write.

## macOS notes

- **Input Monitoring.** Opening a keyboard needs Input Monitoring permission for the terminal app running
  `rkkb` (System Settings → Privacy & Security → Input Monitoring). An app that was updated while it was running
  must be restarted before the permission applies to it.
- **Karabiner-Elements** holds keyboards exclusively. When it's running, `rkkb --write` stops Karabiner's user
  agents for the few seconds of the write and starts them again afterwards, even if the write fails. That's the same
  thing Karabiner's menu **Quit** does. `karabiner.json` isn't touched. The root Karabiner daemon keeps running; it
  doesn't hold the keyboard. To do it by hand:

  ```bash
  AGENTS="/Applications/Karabiner-Elements.app/Contents/Helpers/Karabiner-Elements Non-Privileged Agents v3.app/Contents/MacOS/Karabiner-Elements Non-Privileged Agents v3"
  "$AGENTS" unregister-core-agents   # Karabiner lets go of the keyboard
  "$AGENTS" register-core-agents     # Karabiner back on
  ```

- **"another app holds it exclusively"** means some other remapper still has the keyboard grabbed. Quit it and
  retry. Apps that only read keyboards (Wispr Flow, for example) don't block the write.

## Where the data comes from

Keyboard layouts are RK's own `KB.ini` files as Kludge Knight ships them, fetched from its GitHub at a pinned
commit and cached in `~/.cache/kludge-cli/`. To use a local checkout instead, set `KLUDGEKNIGHT_DIR`.

## License and credits

GPL-3.0-or-later. The buffer encoding is ported from Kludge Knight's `BufferCodec.ts`, which is itself derived
from [Rangoli](https://github.com/rnayabed/rangoli) by Debayan Sutradhar. Firmware codes, layouts and the S70
captures used in the tests come from Kludge Knight.
