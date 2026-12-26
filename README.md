# Divine Presence

A dark Omarchy theme with 90 biblical wallpapers for a 3∶2 display. The opening sequence follows a thread of gold from the burning bush to the sealed scroll. The wider collection moves from Genesis to Revelation through stone, bronze, textile, glass and painted scenes.

[Browse the gallery](GALLERY.md) · [Find a passage](PASSAGES.md) · [Explore the palette](PALETTE.md) · [Read the opening six](Opening-six.txt)

![Holy Ground on a Framework 13 desktop](preview.png)

## A terminal in the evening light

Foot displays the first six readings and the sixteen terminal colours against *Bright Morning Star*. Both screenshots were captured on a Framework 13 running Omarchy 4.6.3-1 at 2256 × 1504 with 2× scaling.

![Foot with the Divine Presence palette and Bright Morning Star](gallery/terminal.png)

## Install

Run the following once. Omarchy clones and activates the theme. Save any changes to a previous checkout before reinstalling because Omarchy replaces the destination directory.

```bash
omarchy theme install https://github.com/sthuizen/omarchy-divine-presence-theme.git
```

Select it again with `omarchy theme set divine-presence`. Omarchy uses [colors.toml](colors.toml) to render its own shell, lock screen, Hyprland, terminal and editor configuration. The theme ships no executable hooks or application overrides. New terminal windows pick up the palette on launch.

## Wallpapers and rotation

Use `omarchy theme bg next` to advance or `omarchy theme bg-switcher` to choose a scene. To go straight to the burning bush, run

```bash
omarchy theme bg set "$HOME/.local/state/omarchy/current/theme/backgrounds/01-Holy-Ground.webp"
```

For automatic changes, the optional [Wallpaper Rotation plugin](https://github.com/sthuizen/omarchy-wallpaper-rotation-plugin) provides sequential and shuffle modes. If it is already installed, open its bar panel and choose the interval. To install it separately, run

```bash
omarchy plugin add https://github.com/sthuizen/omarchy-wallpaper-rotation-plugin.git --enable --yes
```

The plugin follows the active theme. Disable its timer before returning to a desktop with a separate wallpaper scheduler. Installing Divine Presence alone leaves rotation settings untouched.

## Switch away or remove

Choose a different installed theme first. This example uses the bundled Starship theme. The second command removes the local Divine Presence checkout, including local edits.

```bash
omarchy theme set starship
omarchy theme remove divine-presence
```

## Compatibility checks

On the Framework, all 23 Omarchy templates rendered. The bar, menu, notifications, app grid and Foot were checked on screen. Aether loaded the expected Neovim colours. The lock and VS Code configurations were inspected without locking the session or launching VS Code.

Wallpaper Rotation 1.1.0 enumerated all 90 files. Its controller advanced from 89 to 90, wrapped to 01 and chose a different scene in shuffle mode. These checks used the live desktop with isolated plugin settings and no persistent plugin timer.

## Image quality and provenance

All 90 WebP wallpapers are 2256 × 1504. Scenes 01–06 were generated individually. Eleven later scenes were redrawn individually at 1536 × 1024 and enlarged for the Framework display. The other 73 were separated from four-image sheets and enlarged. Fine details in those scenes can look softer. Some stained-glass pieces retain narrow dark outer edges. Displays with different proportions may crop the compositions.

### Artwork revisions

| Scenes | Changes |
|---|---|
| 09, 12, 24, 38, 43, 76, 80 | Reframed the angels to show both wings. Some scenes use fewer figures so each silhouette is clear. |
| 13 · Wrestling at Peniel | Separated the wrestlers’ arms and gave each a distinct grip. |
| 73 · Great High Priest | Removed the misplaced jewelled breastplate from the back of the robe. |
| 78 · First and Last | Arranged seven lampstands around the figures. See Revelation 1:12–17. |
| 82 · Faithful and True | Corrected the white horse’s forelegs and hooves. |

The [gallery](GALLERY.md) shows the revised images. The earlier versions remain in Git history.

The artwork was generated with ChatGPT under the direction of sthuizen. Material names describe the visual treatment. Scripture references and interpretations accompany the artwork without reproducing a Bible translation. See [licensing](LICENSE).

To verify the palette and wallpaper files, run `sha256sum -c SHA256SUMS` in the repository root.
