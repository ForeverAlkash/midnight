# midnight for Prism

A [quickshell](https://quickshell.outfoxxed.me) theme for my [rice](https://github.com/ForeverAlkash/rice) — a Prism fork (Hyprland shell) with a JSON theme engine.

Deep blue glass: translucent panels over the frosted wallpaper (the shell enables Hyprland blur for its own panels while the theme is on), big radii, blue outlines, a blue→purple gradient, Figtree. It restyles Hyprland's windows to match: 14 px rounding, a 1 px blue gradient border, no shadow.

| | |
|---|---|
| ![Home tab](screenshots/hometab.png) | ![Drawer](screenshots/drawer.png) |
| ![System search](screenshots/search.png) | ![Wallpaper picker](screenshots/wallpapers.png) |

Home tab · drawer · system search · wallpaper picker

## Install

Requires the shell from [ForeverAlkash/rice](https://github.com/ForeverAlkash/rice) (it carries the theme engine, `common/Themes.qml`).

```bash
qs ipc call theme install https://raw.githubusercontent.com/ForeverAlkash/midnight/main/midnight.json
```

That one command downloads the theme into `~/.config/quickshell/themes/`, checks it, and it shows up in dashboard → Settings → Theme — pick it there, or:

```bash
qs ipc call theme use midnight
```

The Figtree font (OFL, in `fonts/`) ships with the repo — copy it into `~/.config/quickshell/themes/fonts/` as well (or clone the whole folder).

## Credits

- [refact0r/midnight-discord](https://github.com/refact0r/midnight-discord) — the palette, ported verbatim from the built theme CSS
- [Figtree](https://fonts.google.com/specimen/Figtree) (OFL, in `fonts/`) — the theme font
