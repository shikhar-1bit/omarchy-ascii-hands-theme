# ASCII Hands for Omarchy

An Omarchy theme with animated ASCII hands reaching toward a mint Omarchy mark. The palette uses the animation's black canvas, white hands, and exact mint highlight (`#7dffbe`).

## Screenshots

![ASCII Hands theme and terminal colors](screenshots/3-colors.png)

| Desktop wallpaper | Theme palette |
| --- | --- |
| ![ASCII Hands desktop](screenshots/1-desktop.png) | ![Palette foundation](screenshots/2-palette.png) |

## Install

```sh
omarchy theme install https://github.com/shikhar-1bit/omarchy-ascii-hands-theme
omarchy theme set "Ascii Hands"
```

Choose either the reaching hands or the OMARCHY wordmark in Omarchy's background picker. Each has its own still, intro, and 18-second loop. Omarchy pauses animated backgrounds on battery and when animations are disabled.

![Alternate OMARCHY wordmark wallpaper](backgrounds/2-omarchy-wordmark.png)

## Contents

- `colors.toml` — colors for Omarchy and its themed applications.
- `backgrounds/1-ascii-hands.png` — the still used by the picker and lock screen.
- `backgrounds/intros/1-ascii-hands.mp4` — the short entrance animation.
- `backgrounds/loops/1-ascii-hands.mp4` — the live background.
- `backgrounds/2-omarchy-wordmark.png` — the alternate wordmark still, with matching intro and loop under `backgrounds/intros/` and `backgrounds/loops/`.
- `preview.png` — theme preview for the picker and registry.
- `source/animation.html` — the self-contained artwork and animation source. Its motion repeats every 18 seconds after the intro.
- `source/wordmark.html` — the alternate wordmark animation source, with a mint light sweep.

Artwork and animation by [shikhar-1bit](https://github.com/shikhar-1bit). The Omarchy mark belongs to the Omarchy project.

The original theme artwork, animation, and palette are available under the [MIT License](LICENSE). This license does not grant rights to the Omarchy name or mark.
