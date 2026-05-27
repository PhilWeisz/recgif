# recgif

A simple X11 rectangle GIF screen recorder for Arch / Manjaro — a small,
maintained replacement for the deprecated Peek.

Drag a rectangle, get a floating toolbar, record, and export a high-quality
GIF. No daemon, no config, one small Python/GTK script orchestrating the tools
Arch already does well: [`slop`](https://github.com/naelstrof/slop) for region
selection, `ffmpeg` for capture, and [`gifski`](https://gif.ski) for encoding
(all three are in the official `extra` repo).

## How it works

1. **Drag** a rectangle to pick the region (powered by `slop`).
2. A floating **Rec / Stop / Rect / Save** toolbar appears next to the region.
3. **Rec** → a 3-2-1 countdown, then capture begins; a red border frames the
   live region (drawn *outside* the captured area, so it never ends up in the
   GIF).
4. **Stop** → finalizes the capture; **Save** activates.
5. **Rect** → reselect the region.
6. **Save** → a file chooser, then `gifski` exports a polished GIF.

Capture goes to a lossless temp video first; the GIF is built only on **Save**,
so re-saving is cheap and quality stays high.

## Install

### From the AUR (once published)

```sh
yay -S recgif        # or: paru -S recgif
```

### Manually

```sh
sudo pacman -S python python-gobject gtk3 python-cairo ffmpeg slop gifski
install -Dm755 recgif /usr/local/bin/recgif
```

## Usage

```sh
recgif                 # drag a rectangle, then use the toolbar
recgif --fps 20        # smoother (bigger files)
recgif --cursor        # include the mouse pointer
recgif --countdown 0   # skip the countdown
recgif -q 100          # max gifski quality
recgif -o ~/Videos     # default folder for the save dialog
```

| Flag | Default | Meaning |
|------|---------|---------|
| `-r, --fps` | `15` | capture/output frame rate |
| `-q, --quality` | `90` | gifski quality (1–100) |
| `-c, --countdown` | `3` | seconds before capture (0 disables) |
| `--cursor` | off | include the mouse cursor |
| `-o, --output-dir` | `~/Pictures` | save-dialog starting folder |

## Requirements

- An **X11 / Xorg** session (Wayland's `x11grab` region capture is unreliable;
  recgif warns if it detects Wayland).
- `python`, `python-gobject`, `gtk3`, `python-cairo`, `ffmpeg`, `slop`, `gifski`.

## License

MIT — see [LICENSE](LICENSE).
