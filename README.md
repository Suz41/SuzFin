# SuzFin

Custom Jellyfin theme based on Abyss (`suzfinAPPLE` branch — Apple TV+ / tvOS 26 Liquid Glass UI).

## What's Included

- **Liquid Glass UI** — translucent frosted pill navigation, specular inner rims, circular glass header buttons, and `Inter` webfont fallback (SF Pro on Apple devices)
- **Live Backdrop & Ambient Canvas** — full-bleed cinematic movie/show backdrops with smooth obsidian vignette fade, plus a subtle midnight glow when no backdrop is active
- **Apple TV+ Widescreen Hero Details** — logo-led hero with left-aligned metadata, white **Play/Resume** pill, circular Liquid Glass action buttons, synopsis up front, and slim frosted Video/Audio/Subtitle pills below
- **Clean Cards & Progress Bars** — hidden center play button, glossy hover sheen & lift, floating white pill progress bars across Home and library views
- **Transparent Video Player** — no blur/chrome on player controls, clean white top title, and top-right PG rating badge

## Installation

Add the following import to your Jellyfin Custom CSS:

```css
@import url("https://cdn.jsdelivr.net/gh/Suz41/SuzFin@suzfinAPPLE/theme.css");
```

> If your browser or CDN serves a cached copy after updates, hard-refresh (`Ctrl+Shift+R`) or pin the `@suzfinAPPLE` ref to the latest commit SHA.

## Credits

- [Abyss](https://github.com/AumGupta/abyss-jellyfin)

## License

MIT
