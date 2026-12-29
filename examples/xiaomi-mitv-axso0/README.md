# Xiaomi MiTV-AXSO0: a fast setup for a 1 GB TV

This page sets up the Shield fork ([FORK.md](../../FORK.md)) on a MiTV-AXSO0. Speed comes first, looks second.
**Nobody has tested `config.json` and `debloat-keep-voice-cast.txt` on this TV yet.** The packages in the list come
from `debloat.txt`, which was used on this model.

## Files

| File | What it does |
|---|---|
| `config.json` | The light theme. |
| `debloat-keep-voice-cast.txt` | The first cleanup list. It keeps voice search, casting, streaming apps and firmware updates. |
| `debloat.txt` | The full list. It also turns off the things above. |

## Why this TV is slow

A `getprop` from another MiTV-AXSO0 (firmware PI.6036) shows Android's low-memory mode (`ro.config.low_ram=true`),
OpenGL ES 2.0 and a 32-bit system. The TV has 1 GB of RAM. The fork is tuned on a Shield, so the theme turns off
these parts:

| Setting | What stops |
|---|---|
| `animations` false | A key press draws one frame, not a run of frames. This is the largest gain. On another Xiaomi TV one press went from about 20 frames of 40 ms to one frame of about 14 ms ([measurement](../../docs/TROUBLESHOOTING.md#home-is-smooth-after-a-reboot-and-stutters-a-few-hours-later-with-nothing-else-changed)). |
| `top_shelf` off | Up to four large layers over Home, a second copy of the wallpaper, and a search for photos every 20 seconds. |
| `fade_rows` false | An extra off-screen copy of the app grid (about 6 MB of graphics memory at 1080p). |
| `wallpaper` false, `ambient_glow` false | A full-screen picture in memory (about 4 MB at 1080p) and a full-screen glow. |
| `glass_frost` 0, `glass_tint` 0 | The frost, lens and tint that each glass part draws. |
| `grain` 0, `glass_edge` false, `dock_band` false | Small pictures that the launcher makes and keeps in memory. |
| `module_cards` false | The search for add-on cards. |

`top_shelf` is a new key in this fork. Other TVs keep the Top Shelf, because its default is `layered`.

## Install

Use a computer on the same Wi-Fi as the TV. On the TV, sign in to Google first. Then open Settings > Device
Preferences > About, press OK on Build seven times, and turn on USB debugging in Developer options.

Run the commands from the root of this repository. Replace `<tv ip>` with the address of the TV.

Windows (PowerShell, with Android Studio installed):

```powershell
python -m venv tools\venv; tools\venv\Scripts\python.exe -m pip install -r tools\requirements.txt
$env:TV_HOST = '<tv ip>'
tools\venv\Scripts\python.exe -I tools\tv.py --probe
launcher\build-and-install.ps1
tools\theme.ps1 examples\xiaomi-mitv-axso0
tools\disable.ps1 examples\xiaomi-mitv-axso0\debloat-keep-voice-cast.txt
tools\venv\Scripts\python.exe -I tools\tv.py 'settings put global set_auto_play 0'
tools\venv\Scripts\python.exe -I tools\tv.py --reboot
```

macOS or Linux:

```bash
python3 -m venv tools/venv && tools/venv/bin/pip install -r tools/requirements.txt
export TV_HOST=<tv ip>
tools/venv/bin/python -I tools/tv.py --probe
launcher/build-and-install.sh
tools/theme.sh examples/xiaomi-mitv-axso0
tools/disable.sh examples/xiaomi-mitv-axso0/debloat-keep-voice-cast.txt
tools/venv/bin/python -I tools/tv.py 'settings put global set_auto_play 0'
tools/venv/bin/python -I tools/tv.py --reboot
```

- The TV asks you to allow debugging at the first command. Press OK.
- Stop if `--probe` does not say `MiTV-AXSO0`.
- `set_auto_play 0` makes the TV start on Home and not on the empty antenna input.
- Do not use the `HomeKeyService` or `InputKeyService` option at first. On the similar MiTV-AXSO1 the helper stopped
  held volume ([note](../../docs/devices/xiaomi-mitv-axso1-mi-button.md)).
- Do not install the add-ons at first. Each one is one more app in memory.

## Check on the TV

1. Home opens after the restart.
2. The focus moves at once when you hold an arrow button.
3. A held volume button keeps changing the volume.
4. HDMI, Live TV, voice search and casting work.
5. Netflix, Prime Video and YouTube play a video.

To measure Home, run `tools/bench.py`. It changes nothing on the TV. Run it before and after a change.

When all is well, turn USB debugging off on the TV. Then check that the port is closed:
`tools/adb-closed.py <tv ip>`.

## Change the look

Hold OK on the gear, then open the launcher settings. Turn on one thing at a time under Look or Top Shelf. Turn it
off again if Home gets slow. Do not start with a Style, because a Style brings back the wallpaper and the glass.

## Undo

Turn USB debugging on again, then run these commands.

Windows:

```powershell
$env:TV_HOST = '<tv ip>'
tools\restore.ps1 examples\xiaomi-mitv-axso0\debloat-keep-voice-cast.txt
tools\venv\Scripts\python.exe -I tools\tv.py 'settings put global set_auto_play 1'
tools\theme.ps1 -Reset
```

macOS or Linux:

```bash
export TV_HOST=<tv ip>
tools/restore.sh examples/xiaomi-mitv-axso0/debloat-keep-voice-cast.txt
tools/venv/bin/python -I tools/tv.py 'settings put global set_auto_play 1'
tools/theme.sh --reset
```

The restore script turns the packages on again and gives Home back to the TV's own launcher.
