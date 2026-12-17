<h1 align="center">
  <img src="assets/cover.svg" width="100%" alt="Starship Dawn · A dark theme for Omarchy">
</h1>

<p align="center">
  <a href="#installation">Install</a> &nbsp; ✦ &nbsp;
  <a href="#how-three-themes-shaped-dawn">Inspiration</a> &nbsp; ✦ &nbsp;
  <a href="#wallpapers">Wallpapers</a> &nbsp; ✦ &nbsp;
  <a href="GUIDE.md">Illustrated guide</a> &nbsp; ✦ &nbsp;
  <a href="#credits-and-license">Credits</a>
</p>

<p align="center">
  <em>How do you keep a sunrise in view when a terminal fills the screen?</em>
</p>

**Starship Dawn** is a dark theme for [Omarchy](https://omarchy.org/).
It takes the green sky and sunlit smoke of a Starship launch into the
terminal. Warm ivory text sits on deep blue-green ink. A thin line of
rose and apricot follows the window you’re working in.

New to themes? [Open the illustrated guide](GUIDE.md) to read the colors
on a desktop, try them in a terminal and make your first edit on a copy.

## Installation

On Omarchy, run these commands in a terminal. They install the theme
in a new folder and prepare six wallpapers from the stock
[`omarchy-themes-backgrounds` package](https://github.com/omacom/omarchy-themes-backgrounds).
You can preview everything before switching.

```bash
dawn="$HOME/.config/omarchy/themes/starship-dawn"
mkdir -p "$HOME/.config/omarchy/themes" &&
  mkdir "$dawn" &&
  git clone https://github.com/arpitjalan/omarchy-starship-dawn.git "$dawn" &&
  "$dawn/setup-wallpapers" &&
  omarchy agent look theme "$dawn"
```

The last command prints the path to a preview image. If the folder already
exists, the setup stops to protect your copy. If you already cloned this
repository there, run `"$dawn/setup-wallpapers"` from the same terminal.

Choose **Starship Dawn** in the theme picker or run the following command.

```bash
omarchy theme set "Starship Dawn"
```

[![Illustrated desktop with a rose to apricot window border, a sage addition and a coral deletion in a terminal beside a rising rocket.](preview.png)](preview.png)

<p align="center">
  <sub>The theme picker illustration uses Dawn’s colors. The first wallpaper is the Flight 14 Dawn photograph.</sub>
</p>

<details>
<summary>Updating Dawn or switching back</summary>

Run `git -C ~/.config/omarchy/themes/starship-dawn pull --ff-only` to
update your checkout. If Dawn is active, run `omarchy theme refresh` to
reload the colors and keep your wallpaper. Pick any other theme to
switch back. Omarchy’s original Starship remains available with
`omarchy theme set Starship`.

</details>

## How three themes shaped Dawn

The starting point was **Flight 14 Dawn**. Between the clouds, the sky is
almost the green of a pine forest. Lower down, the exhaust lights the
smoke from within. Three Omarchy themes helped turn those details into
colors you can use all day.

<p align="center">
  <img src="assets/guide/horizons.svg" width="640" alt="Each sun shows a source color. Its reflection shows Dawn’s apricot accent, sage green or ivory text.">
</p>

[**Starship**](https://github.com/omacom/omarchy/blob/v4.6.1/themes/starship/colors.toml)
uses orange `#FF9F0A` for both its accent and the color programs request
as green. Dawn softens the accent to apricot `#FFAB73` and pairs it with
the rose of the plume along the focused window’s border.

[**Everforest**](https://github.com/omacom/omarchy/blob/v4.6.1/themes/everforest/colors.toml)
gave the terminal its green. A slightly lighter version of its sage,
from `#A7C080` to `#A7C489`, marks added lines of code. Select a line in
Ghostty and you’ll see the deeper green of the sky behind the text.

[**Kanagawa**](https://github.com/omacom/omarchy/blob/v4.6.1/themes/kanagawa/colors.toml)
gave Dawn its ink and paper. The dark ink takes on the blue-green tint
of the smoke. The ivory brightens from `#DCD7BA` to `#E2DAC1`, giving
ordinary text a **10.8:1** contrast ratio against the background.

![Blue, sea green, sage, rose, apricot and ivory rise over a dark teal horizon, each labeled with its hex value.](assets/palette.svg)

[See every color](colors.toml) · [Learn how the palette works](GUIDE.md#the-palette) · [Try changing the accent](GUIDE.md#your-first-edit)

## Wallpapers

Press <kbd>Super</kbd> + <kbd>Ctrl</kbd> + <kbd>W</kbd> to choose a
wallpaper or run `omarchy theme bg next` to cycle through them in order.

| Order | Wallpaper | Stock theme |
| --- | --- | --- |
| 1 | Flight 14 Dawn | Starship |
| 2 | Starbase Liftoff | Starship |
| 3 | Engine Cluster | Starship |
| 4 | Morning Pad | Starship |
| 5 | Tree Tops | Everforest |
| 6 | The Great Wave off Kanagawa | Kanagawa |

The [wallpaper helper](setup-wallpapers) copies those six stills from
`/usr/share/omarchy/themes/` into the theme’s local `backgrounds/`
folder. It needs no network access or administrator privileges. The
image files stay out of Git. If you used `omarchy theme install` directly,
run the helper once and select Dawn again to load the wallpapers.

Tested with Omarchy 4.6.1 and `omarchy-themes-backgrounds` 2026.12.01.
If a file is missing, check your installed package with
`pacman -Q omarchy-themes-backgrounds`.

## Credits and license

Starship Dawn by [Arpit Jalan](https://github.com/arpitjalan).
Built for [Omarchy](https://github.com/omacom/omarchy) with thanks to
Erik Johansson for [Starship To Orbit](https://github.com/erikrjohansson/omarchy-starship-to-orbit-theme),
sainnhe for [Everforest](https://github.com/sainnhe/everforest) and
Tommaso Laurenzi for [Kanagawa](https://github.com/rebelot/kanagawa.nvim).

The theme, guide and original illustrations are available under the
[MIT License](LICENSE). The six stock wallpapers have separate rights.
See [credits and source notes](NOTICE.md) for the SpaceX photographs,
the forest recolor and the print after Katsushika Hokusai.

This is an independent community theme with no affiliation with SpaceX or Omarchy.
