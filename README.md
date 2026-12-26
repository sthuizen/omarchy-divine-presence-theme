# Divine Presence

A dark Omarchy theme with 90 biblical wallpapers for a 3∶2 display. The opening sequence follows a thread of gold from the burning bush to the sealed scroll. The wider collection moves from Genesis to Revelation through stone, bronze, textile, glass and painted scenes.

[Browse the gallery](GALLERY.md) · [Find a passage](PASSAGES.md) · [Explore the palette](PALETTE.md) · [Read the opening six](Opening-six.txt)

[![Holy Ground](gallery/01.webp)](backgrounds/01-Holy-Ground.webp) [![The Fourth in the Furnace](gallery/04.webp)](backgrounds/04-The-Fourth-in-the-Furnace.webp)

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

## Image quality and provenance

All 90 WebP files decode at 2256 × 1504. Scenes 01–06 were generated individually. Scenes 07–90 were separated from four-image sheets and enlarged. Expect softer fine detail and recurring poses in the later scenes, especially the riders in 82–85. A few stained-glass images retain narrow dark outer edges. All original exports are preserved. Other display ratios may crop the compositions.

The artwork was generated with ChatGPT under the direction of sthuizen. Material names describe the visual treatment. Scripture references and interpretations accompany the artwork without reproducing a Bible translation. See [licensing](LICENSE).

To verify the palette and original exports, run `sha256sum -c SHA256SUMS` in the repository root.
