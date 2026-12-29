# Shield fork: glass, remote buttons, styles, widgets and a Top Shelf

A fork of the [Clean Your TV](README.md) launcher, tuned on an NVIDIA SHIELD TV Pro (2019) at 4K,
Android TV 11. It is a heavy restyle and larger than upstream's APK size gate, so it lives here and
not in a pull request. Build it from source: `launcher/build-and-install.ps1` (or `.sh`) as in the
main README.

![Home on the Shield](docs/shield-home.jpg)

## What it adds

- **Remote buttons**: map any button to an app or action as press, hold or double press, set on the
  TV (`KeyMap`, `RemoteKeysActivity`, with the key helper capturing the button).
- **Style presets** ("Clean Look") that change colours, wallpaper, dock and columns together, and a
  grouped settings side panel with a popup picker per row; hold OK on a row for its tip.
- **Move mode**: pick up an app tile and move it with the D-pad.
- **A Top Shelf** above the dock: the focused app's own "continue watching" artwork when the
  Continue watching add-on is installed, otherwise a slow photo or wallpaper backdrop.
- **Widgets**: a weather chip and a brightness control that sit beside the clock or in the top bar,
  each supplied by an add-on in `addons/`. The launcher asks neither for a permission.
- **Top bar**: a red/green icon-only VPN button, a Discover pill that opens the Continue watching
  hub, and an icon, text or both style for the top-bar buttons.
- **Glass everywhere**: the dock band, top-bar pills, widget chips, Up next cards, menus and panels are frosted
  glass made from the picture actually on screen (the wallpaper, the Top Shelf photo or a show's artwork), with
  a slight lens and a bent rim, an edge light, a dark tint and fine film grain. It is baked once per picture, not
  a live blur, so it costs nothing per frame. One shared library (`Grain`, `Frost`, `GlassSurface`,
  `GlassDrawable`, `GlassLook`) draws all of it, the clock screensaver's glow included.
- **Rounded icons**: Material Symbols Rounded for every launcher icon, from one `Icons` class. Wi-Fi bars follow
  the signal and the Brightness sun fills with the level. The animated weather art stays as it was.
- **Readable text over any picture**: soft shadows on the clock, date, greeting, weather and Top Shelf text, and
  shades behind them that get stronger over bright pictures.
- **A soft fade** at the top and bottom of the app grid as it scrolls, in every theme.
- **Horizon**, a theme and a Style: a big frosted-glass clock set into five landscape scenes, the scenery
  overlapping the bottom of the digits, with the date and weather above it. The scene follows the time of day
  (dawn, day, golden hour, night) and the weather (fog, rain, snow or overcast by day). The Top Shelf is text
  only over it, and Brightness sits next to the network pill. The scenes come from
  [couch-tv](https://github.com/Seagey/couch-tv) (MIT). `tools/make-scene.py` turns any photo into another
  Horizon scene, offline ([tools/make-scene.md](tools/make-scene.md)). No AI runs anywhere.

## The launcher menu

The gear in the top bar opens a settings side panel. OK on a row opens a small popup picker next to it, and
holding OK on a row shows a one-line tip for what it does. Rows are in five groups:

| Group | Rows |
|---|---|
| **Home layout** | Columns (4 to 7), rows of apps under the dock (0 to 3), Open on start |
| **Look** | Style, Wallpaper, Clock (system, 12 or 24 hour), **Widgets**, Icons (rounded or classic), Animations, Advanced effects, then a **Glass** sub-group: Opacity, Frost, Tint, Edge light, Refraction, Grain |
| **Top Shelf** | Top Shelf (layered or off), App artwork, Photos, Photo themes, Fetch a new photo, Change every (10 s to 1 hour), Photo credit |
| **Buttons & remote** | Remote buttons (press, hold or double press), Top bar buttons (icons, text, both, mixed or one choice per button), Reorder apps, Edit dock |
| **System** | Default Home (switch to the TV's original Home), TV settings, Reset Theme |

- **Style** picks a Clean Look preset: the launcher's own look, Cinematic (artwork shelf, glass dock), Glass,
  Aurora, Minimal, Six columns or Horizon. Applying one restarts Home and keeps your dock apps, columns, remote
  buttons, VPN button and weather settings. Choosing one over a theme you pushed yourself saves that look first,
  and a **Previous look** row brings it back (with your own widget positions).
- **Glass > Opacity** is how solid every glass surface is (the dock band's old opacity row, now for all glass).
- **Reset Theme** says how many changes it will clear before it does, and goes back to the theme's own settings.
- Rows that need an add-on, such as Photos, are greyed with a reason while it is missing or too old.

## Widget positions

**Look > Widgets** in the menu lists what is installed. Choosing a widget asks "Where should it go?" and offers four
places on Home:

1. Beside the clock
2. Beside weather
3. Top bar, before the buttons
4. Top bar, after the buttons

Each place says whether it is free, "now" for the current one, or "Taken by" another widget. Picking a taken place
swaps the two when the other widget can live there, and says so; when it cannot, it asks you to move or remove
it first. **Remove from Home** takes a widget off. In the screenshot above, the brightness button sits next to
the clock and the weather chip follows it.

Each widget has its own settings:

- **Weather**: unit (same as the Weather add-on, Celsius or Fahrenheit), whether to show the place on Home (off
  by default), and the city.
- **Brightness**: step size (automatic, 5% or 10%) and style (icon and level, level only, icon only). It needs
  Android's "display over other apps" permission for the Brightness add-on and says so when it is missing.

A widget whose add-on is not installed shows "Not installed" instead of failing.

## Discover

The compass button in the top bar opens the **Continue watching** hub from the optional add-on in
`addons/continue-watching`: everything you are partway through, with the title's own picture, a resume bar and the
episode and time left. OK starts the title in its app.

- **Grouped by app**: one section per app that has something to resume, with the app's icon, name, how many
  titles, and the row they came from. The app you watched most recently comes first.
- **Sources you add yourself**: a tile grid with a status dot per source and a **+ Add source** tile. Sources are
  Android TV's Watch Next rows from apps that publish them, preview channels such as Plex and Netflix, and your
  own Jellyfin server. Nothing shows until you add it; channels named like "Continue watching" start on and the
  rest start off.
- **Top Shelf feed**: the same data lets the launcher show the focused app's artwork above the dock. It has a
  switch; off, the launcher gets nothing and the cached pictures are deleted.

The add-on's README has the full list of what it reads and sends.

## Permissions and network

- **The launcher** has no `INTERNET` permission and makes no network request, as upstream. Its
  manifest differs from upstream only by `<queries>` entries for the three add-ons below and new
  internal settings screens. It adds no `uses-permission`.
- **Add-ons are optional**, each its own app, and none is built into the launcher:
  - `addons/continue-watching` (`INTERNET`, `READ_TV_LISTINGS`): your Jellyfin server, if you add
    one, the picture addresses other apps publish, and, for the Top Shelf photos,
    `commons.wikimedia.org` and `upload.wikimedia.org` only. No account or identifier is sent.
  - `addons/weather` (`INTERNET`, `RECEIVE_BOOT_COMPLETED`): `api.open-meteo.com`,
    `geocoding-api.open-meteo.com` and `air-quality-api.open-meteo.com`. The city name is shared
    with the launcher only if you turn on "Show place on Home" (off by default).
  - `addons/brightness` (`SYSTEM_ALERT_WINDOW`, `FOREGROUND_SERVICE`, `RECEIVE_BOOT_COMPLETED`):
    no network.
- Nothing is collected beyond the above. The key helper is an accessibility service that stays off
  until you turn it on, and reads only the buttons you mapped.

## Defaults

The defaults in `config.xml` are upstream's, except the glass and the icons, which are on for every theme here:
`grain` 6, `glass_edge` true, `glass_frost` 60, `glass_tint` 35, `glass_refraction` true, `icon_style` rounded.
A theme can turn any of them down or off. Everything else above is chosen on the TV or by a theme. A personal
setup (dock apps, remote buttons, clock and date layout) belongs in your own theme's `config.json`, so a fresh
build of this fork plus your theme gives the same Home.

`top_shelf` is `layered`; a theme can set it to `off` for a TV with a slow GPU or 1 GB of RAM. `short_menu` is off; a
theme can turn it on to hide the styles, widgets, motion, glass effects and Top Shelf rows of the menu.

## A light setup for a 1 GB TV

[examples/xiaomi-mitv-axso0](examples/xiaomi-mitv-axso0/README.md) sets this fork up on a Xiaomi MiTV-AXSO0 (Android 9,
1 GB): a theme with small wallpapers that change and with the Top Shelf, glass effects and motion off, a cleanup list,
and the install and undo steps, also from an Android tablet with Termux. `.github/workflows/mitv-apk.yml` builds its
APK. The first version runs on one TV of that model.

## Tested on

NVIDIA SHIELD TV Pro (2019), Android TV 11, SHIELD Experience 9.2.4. Not tested on other TVs.
Launcher unit tests and `lintRelease` pass; the release APK is about 3 MB (Horizon's scenes are bundled for the
Style picker).
