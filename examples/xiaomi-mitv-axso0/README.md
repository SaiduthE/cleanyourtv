# Xiaomi MiTV-AXSO0: a fast setup for a 1 GB TV

This page sets up the Shield fork ([FORK.md](../../FORK.md)) on a MiTV-AXSO0. Speed comes first, looks second.
The app and the first version of the theme run on one MiTV-AXSO0 (firmware 6036, 720p, 1 GB). The dock
band shows there, and PatchWall stayed off after a restart. **The short menu is not tested on a TV yet.** The packages
in the list come from `debloat.txt`, which was used on this model.

## Files

| File | What it does |
|---|---|
| `config.json` | The light theme. |
| `wallpapers/` | 11 pictures from the [scenes theme](../../themes/scenes/config.json), made smaller for a 720p screen (about 0.5 MB in all). |
| `debloat-keep-voice-cast.txt` | The first cleanup list. It keeps voice search, casting and streaming apps. It turns off the Xiaomi updater, so the TV may not look for firmware updates. |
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
| `ambient_glow` false, `app_glow` false | The full-screen glow behind the apps. |
| `glass_frost` 0, `glass_tint` 0 | The frost, lens and tint that each glass part draws. |
| `grain` 0, `glass_edge` false | Extra detail that the launcher draws into each glass part. |
| `module_cards` false | The search for add-on cards. |

The dock has a plain dark band. The launcher draws it once and keeps it as one picture (less than 1 MB at 720p). Change
how solid it is in Launcher settings > Look > Dock opacity.

The wallpaper changes every hour, only while Home is on the screen. This is light:

- One picture stays in memory: about 2 MB at 720p, 4 MB at 1080p. Android can take it back when an app needs memory.
- A change loads one new picture in the background. For about half a second the old and the new picture are both in
  memory. There is no fade, so no extra frames.
- The pictures have the size of a 720p screen, so the TV does not make them smaller.
- The picture takes the place of the background colour, so Home does not draw an extra full-screen layer.

`wallpaper_rotation_minutes` in `config.json` sets the time. To keep one picture, or none, open Launcher settings >
Look > Wallpaper. **Theme default** starts the changes again.

The theme has no widgets. Weather and brightness need add-on apps, and this guide does not install them.

`top_shelf` is a new key in this fork. Other TVs keep the Top Shelf, because its default is `layered`.

## Before you install

1. On the TV, sign in to Google first.
2. Open Settings > Device Preferences > About and press OK on Build seven times.
3. Turn on USB debugging in Developer options.
4. Find the address of the TV in Settings > Network & Internet.

Then use one of the two ways below. The device must be on the same Wi-Fi as the TV.

## Install from an Android tablet or phone

GitHub builds the app and [Termux](https://termux.dev) installs it. An SSH app such as
Termius cannot do it, because the commands need `adb`.

### 1. Install the tools in Termux

Update Termux fully first. With old packages, `adb` can stop with `CANNOT LINK EXECUTABLE`. Paste one block at a time,
and wait until it ends. If the update asks about a settings file, press Enter to keep yours.

```bash
pkg update -y && pkg upgrade -y
```

```bash
pkg install -y python python-pip && \
pkg install -y python-cryptography git android-tools openssl-tool unzip && \
adb version
```

```bash
cd ~ && git clone --depth 1 -b mitv-axso0-light https://github.com/SaiduthE/cleanyourtv && \
cd cleanyourtv && \
python -m venv --without-pip --system-site-packages tools/venv && \
tools/venv/bin/python -m pip install adb-shell==0.4.4 rsa==4.9.1
```

```bash
termux-setup-storage
```

If the setup of `python-cryptography` says `pip3: not found`, install `python-pip`. Then run
`apt install --reinstall -y python-cryptography`.

Do not use `tools/requirements.txt` here. It asks pip for its own `cryptography`, and that can start a long build in
Termux. The `python-cryptography` package gives you a ready one.

### 2. Make the signing key, one time

Android accepts an update only when it has the same key as the installed app. Make one key and keep it:

```bash
(umask 077; mkdir -p ~/mitv-key; cd ~/mitv-key
openssl req -x509 -newkey rsa:2048 -nodes -days 10000 -subj "/CN=Mi TV launcher" -keyout key.pem -out cert.pem
openssl pkcs12 -export -name androiddebugkey -inkey key.pem -in cert.pem -passout pass:android -out debug.keystore
openssl base64 -A -in debug.keystore -out secret.txt)
cat ~/mitv-key/secret.txt
```

Copy the long line. On GitHub, open the fork, then Settings > Secrets and variables > Actions > New repository secret.
The name is `MITV_DEBUG_KEYSTORE`. The value is the long line. Do not put the key in the repository or in a message.
Keep a copy of the `mitv-key` folder in a private place.

### 3. Get the APK

1. Open the Actions tab of the fork. If GitHub asks, turn the workflows on.
2. A push to `mitv-axso0-light` starts the **Mi TV APK** build. The build stops if the key is missing. Then add the key,
   open that build and use Re-run all jobs.
3. Open the step **The APK has the right key**. The two certificate lines must be the same.
4. Open the finished build and download `mitv-launcher` at the bottom. You must be signed in to GitHub.

### 4. Install on the TV

Replace `<tv ip>` with the address of the TV. If the browser unpacked the download, copy `app-release.apk` to the same
folder instead of the `unzip` command.

```bash
cd ~/cleanyourtv
APK_DIR=launcher/app/build/outputs/apk/release
mkdir -p "$APK_DIR"
unzip -o ~/storage/downloads/mitv-launcher.zip -d "$APK_DIR"
export TV_HOST=<tv ip> TV_ADB_BINARY=adb
adb connect "$TV_HOST:5555"
tools/venv/bin/python -I tools/tv.py --probe
SKIP_BUILD=1 launcher/build-and-install.sh
tools/theme.sh examples/xiaomi-mitv-axso0
tools/disable.sh examples/xiaomi-mitv-axso0/debloat-keep-voice-cast.txt
tools/venv/bin/python -I tools/tv.py 'settings put global set_auto_play 0'
tools/venv/bin/python -I tools/tv.py 'sync'
sleep 30
tools/venv/bin/python -I tools/tv.py --reboot
```

The TV asks one time to allow debugging, because `TV_ADB_BINARY` makes the scripts use the key of `adb`. If `--probe`
says that the TV is not authorized, press OK on the TV and run `adb connect` again. After the restart, run
`adb connect` again before the next command. When you finish, run `adb kill-server` and turn USB debugging off.

### Replace an app that has another key

`INSTALL_FAILED_UPDATE_INCOMPATIBLE` means that the app on the TV has another key. The first builds of
this branch had a one-time key each, and nobody has those keys. You must remove such an app one time. Builds that have
the step **The APK has the right key** install over each other.

You lose the choices that you made on the TV: the order of the apps, the dock, the menu settings and the remote buttons.
The theme goes too, so the last command sends it again. The cleanup list stays: PatchWall and the other apps stay off.

First put the new APK in its folder, as in step 4. This block turns the TV's own launcher on first. It removes the old
app only when that worked, so the TV always has a Home:

```bash
tools/venv/bin/python -I tools/tv.py 'pm enable --user 0 com.google.android.tvlauncher'
tools/venv/bin/python -I tools/tv.py 'pm list packages -e com.google.android.tvlauncher' \
  | grep -q 'package:com.google.android.tvlauncher' && \
tools/venv/bin/python -I tools/tv.py 'pm uninstall com.gathin.tvhome' && \
SKIP_BUILD=1 launcher/build-and-install.sh && \
tools/theme.sh examples/xiaomi-mitv-axso0
```

`build-and-install.sh` turns the TV's own launcher off again, but only after the new app has started. If the install
stops with an error, the TV's own launcher stays as Home.

## Install from a computer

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
tools\venv\Scripts\python.exe -I tools\tv.py 'sync'
Start-Sleep -Seconds 30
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
tools/venv/bin/python -I tools/tv.py 'sync'
sleep 30
tools/venv/bin/python -I tools/tv.py --reboot
```

- The TV asks you to allow debugging at the first command. Press OK.
- Stop if `--probe` does not say `MiTV-AXSO0`.
- `set_auto_play 0` makes the TV start on Home and not on the empty antenna input.
- Do not use the `HomeKeyService` or `InputKeyService` option at first. On the similar MiTV-AXSO1 the helper stopped
  held volume ([note](../../docs/devices/xiaomi-mitv-axso1-mi-button.md)).
- Do not install the add-ons. Each one is one more app in memory.

## Free the storage of PatchWall (optional)

The cleanup list turns PatchWall off. This stops it and frees memory, but its files stay. On the MiTV-AXSO0 that we
have data for, PatchWall is a system app with an updated copy in user storage. You can remove the updated copy and its
data. The built-in copy is on the system partition. To remove that copy for your user frees no storage, so leave it.

Do this after the new Home works:

1. On the TV, open Settings > Apps > See all apps > PatchWall. Look at the size first.
2. Select **Uninstall updates**. If the page says **Uninstall** and not **Uninstall updates**, stop here.
3. Select **Clear data**, then **Clear cache**.
4. Run the cleanup command again, because a removed update can turn PatchWall on again:
   `tools/disable.sh examples/xiaomi-mitv-axso0/debloat-keep-voice-cast.txt`
5. Keep the Xiaomi updater off, or it can download PatchWall again. The cleanup list turns it off.
6. Clear the caches of all apps. On one MiTV-AXSO0 this alone took the free space from 628 MB to 1.4 GB, so you can do
   only this step: `tools/venv/bin/python -I tools/tv.py 'pm trim-caches 4G'`

Do not use `pm uninstall-system-updates` for this. On some Android versions it removes the updates of all system apps.

| Step | Undo |
|---|---|
| Uninstall updates | Turn PatchWall and the updater on. The TV can then download the update again. |
| Clear data | **No undo.** PatchWall loses its settings and its sign-in. |
| Keep the updater off | `tools/venv/bin/python -I tools/tv.py 'pm enable --user 0 com.xiaomi.mitv.updateservice'` |
| Clear the caches | Not needed. Apps make their caches again. |

## Check on the TV

Wait five minutes after the restart. Then compare the TV with the list:

```bash
tools/venv/bin/python -I tools/check.py examples/xiaomi-mitv-axso0/debloat-keep-voice-cast.txt
```

It names each app that is on again. On one MiTV-AXSO0, PatchWall was on again after an immediate restart. The cause is
not confirmed. It can be the restart, which came before Android saved the change, or the Xiaomi updater. The steps above
now wait 30 seconds before the restart, and the list turns the updater off. With both, PatchWall stayed off. If an app
is on again, add `--fix` to the command, wait 30 seconds and restart the TV.

1. Home opens after the restart.
2. The focus moves at once when you hold an arrow button.
3. A held volume button keeps changing the volume.
4. HDMI, Live TV, voice search and casting work.
5. Netflix, Prime Video and YouTube play a video.

To measure Home, run `tools/bench.py`. It changes nothing on the TV. Run it before and after a change.

When all is well, turn USB debugging off on the TV. Then check that the port is closed:
`tools/adb-closed.py <tv ip>`.

## Change the look

The menu of the fork is on. Press OK on the gear for Launcher settings, TV system settings, Edit dock and Reorder apps.
Hold OK on an app to move it. Moves have no animation in this theme.

Launcher settings shows a short list on this TV: columns, rows, wallpaper, clock, icons, dock opacity, remote buttons
and the system rows. `short_menu` in `config.json` hides the styles, widgets, animations, glass effects and Top Shelf.
Other TVs keep the full menu. To try one of the hidden parts, set its key in `config.json` and send the theme again.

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
