# Rose Ink

A dark [Omarchy](https://omarchy.org/) theme inspired by mint and white Keychron Q1 HE keycaps. Teal frames the active window. Rose magenta marks the focused input and the moth in **Papillon**, the default wallpaper.

![Rose Ink with Glassy Foot and btop windows to the left of the veiled figure and rose moth](preview.png)

## Install

```sh
omarchy theme install https://github.com/EmilsValdmanis/omarchy-rose-ink-theme.git
```

Tested on Omarchy 4.6.1. The preview uses Glassy windows, JetBrains Mono and a custom terminal layout. Rose Ink leaves those preferences alone.

## Wallpapers

[Papillon](backgrounds/01-papillon.png) opens with a [six-second moth flight](backgrounds/intros/01-papillon.mp4) that settles into the portrait. With animations or background intros disabled, Omarchy shows the still immediately.

Use `omarchy theme bg next` to cycle through the five wallpapers. Select a thumbnail below to open the full-size image.

| Still Sun | Night Mare |
| --- | --- |
| [![Rose sun above misty peaks](.github/gallery/02-still-sun.webp)](backgrounds/02-still-sun.png) | [![Ivory horse with a rose ribbon](.github/gallery/03-night-mare.webp)](backgrounds/03-night-mare.png) |
| **Undertow** | **Velvet** |
| [![Breaking wave beneath a sliver of rose sky](.github/gallery/04-undertow.webp)](backgrounds/04-undertow.png) | [![Peony and a falling petal](.github/gallery/05-velvet.webp)](backgrounds/05-velvet.png) |

Omarchy remembers your last wallpaper. To return to Papillon while Rose Ink is active, run

```sh
omarchy theme bg set "$HOME/.local/state/omarchy/current/theme/backgrounds/01-papillon.png"
```

## Palette

| Ink | Deep green | Mint | Rose | Soft white |
| --- | --- | --- | --- | --- |
| `#070D0E` | `#354747` | `#89CCB7` | `#E36BA5` | `#EEEAE6` |

Omarchy generates terminal and editor colors from [colors.toml](colors.toml). Rose Ink also supplies [shell controls](shell.controls.toml), [lock screen](shell.lock.toml), [btop](btop.theme) and [T3 Code](t3code.json) colors.

The five artworks were generated with OpenAI image generation at 1672 × 941 and upscaled to 3840 × 2160. The Papillon intro is a 3840 × 2160 H.264 video at 30 fps.
