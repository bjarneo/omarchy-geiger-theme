# Geiger for Omarchy

A dark green theme for [Omarchy](https://omarchy.org/). It shows a 1950s space age world after the bomb, seen through old green glass. All places, machines and the robot are original designs.

![The six wallpapers of Geiger](screenshots/gallery.webp)

## Install

```sh
omarchy theme install https://github.com/bjarneo/omarchy-geiger-theme.git
```

To apply this theme again, run `omarchy theme set Geiger`.

To select the next wallpaper, run `omarchy theme bg next`.

## Wallpapers

| Wallpaper | Scene |
| --- | --- |
| [First Daylight](backgrounds/1-first-daylight.webp) | A shelter door stands half open, with a ruined valley outside. |
| [Good Morning](backgrounds/2-good-morning.webp) | A household robot still waters a dead flower bed. |
| [Brighter Tomorrow](backgrounds/3-brighter-tomorrow.webp) | A cheerful billboard falls apart in front of a destroyed city. |
| [Last Stop](backgrounds/4-last-stop.webp) | A dust storm comes closer to an empty diner. |
| [Scrap Town](backgrounds/5-scrap-town.webp) | People built huts from scrap below a broken highway. |
| [Camp](backgrounds/6-camp.webp) | A traveler left a small fire, high above the city. |

Each WebP image measures 6144 × 3456 pixels.

## Look

- The active window has a hard green border of 2 pixels, without a glow.
- A change of workspace has no animation.
- The code colors are kinds of green. Only rust and brass are not green, so an error and a warning are easy to see.

[`theme.toml`](theme.toml) holds the full theme. An Omarchy version without support for `theme.toml` reads the colors from [`colors.toml`](colors.toml).
