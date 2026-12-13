# Flashing the keyboard on Igor's Mac (2026-12-13)

How the first successful `rkkb apply configs/igor-mac.toml --write` actually went, and what to do next time.

## TL;DR: the recipe that works

```bash
H="/Applications/Karabiner-Elements.app/Contents/Helpers"
AGENTS="$H/Karabiner-Elements Non-Privileged Agents v3.app/Contents/MacOS/Karabiner-Elements Non-Privileged Agents v3"

"$AGENTS" unregister-core-agents          # Karabiner lets go of the keyboard (same as its menu "Quit")
sleep 3
cd ~/gits/kludge-cli   # or wherever it is cloned
uv run rkkb list                          # expect PID 0220
# Skip rkkb's own Karabiner workaround: it doesn't work here and it breaks the config symlink (see below)
uv run python -c "
import contextlib, rkkb
rkkb.karabiner_released = lambda pid: contextlib.nullcontext()
rkkb.app(['apply', 'configs/igor-mac.toml', '--write'], standalone_mode=False)
"
"$AGENTS" register-core-agents            # Karabiner back on
```

Expect `sent 9 reports; saved overrides to ~/.config/rkkb/0220.json`.

## What tripped us up

1. **The keyboard is PID `0x0220`, not `0x00D7`.** Igor's split board reports `SINO WEALTH` / "Bluetooth Keyboard"
   over USB (`ioreg` shows `Transport = USB`; the name is just a generic product string). Kludge Knight's `Cfg.ini`
   names `0220` "RK-S70 Keyboard" and `00D7` "RK SPLIT70 three-mode". `rkkb keys --pid 0x0220` and `--pid 0xD7` give
   the same 74 keys in the same slots, including the m1–m5 macro column. Only the factory defaults of m3/m5 differ,
   and `igor-mac.toml` overrides both. So `igor-mac.toml` is correct for `0220`.

2. **"could not open the keyboard … Input Monitoring" is misleading.** `send()` turns every `OSError` into that
   message. The real error (see it with `hid.device().open_path(...)` then `d.error()`) was:
   `exclusive access and device already open` (0xE00002C5). Input Monitoring for iTerm2 was already fine.

3. **Karabiner holds the device, and rkkb's `karabiner_released` doesn't release it here.**
   `~/.config/karabiner/karabiner.json` is a **symlink** to `~/settings/mac/karabiner.json`. Karabiner doesn't
   reliably reload on an edit made through the symlink, so the "ignore this device" entry never takes effect
   (still blocked after 18 s). Worse, Karabiner then **replaced the symlink with a regular, reformatted copy**. Forcing a
   reload with `karabiner_cli --select-profile` didn't free the device either, and it rewrote the repo file
   (a ~6.7k-line reformat diff in `~/settings`).
   - Fix if it happens again: restore `~/settings/mac/karabiner.json` from git, check the regular file is
     JSON-equal, move it aside, then `ln -s ~/settings/mac/karabiner.json ~/.config/karabiner/karabiner.json`.

4. **Wispr Flow also has the device open, but it isn't the blocker.** Quitting it alone didn't help. No need to quit it.

5. **Only the user-level Karabiner agents need stopping.** After `unregister-core-agents`, the root
   `Karabiner-Core-Service` daemon keeps running, but the device opens fine. Don't touch the privileged daemons.

## Tool fixes worth making (not done yet)

- Report the real hidapi error (`dev.error()`) instead of always blaming Input Monitoring.
- Replace the `karabiner.json` edit with `unregister-core-agents` / `register-core-agents` around the write
  (in a `finally`), or at least resolve the symlink and verify the device actually opened before going on.
