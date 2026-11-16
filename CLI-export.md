Exports a deck to a presentation, a PDF or images.

```sh
s-md-slides export deck.md --to html
s-md-slides export deck.md --to pdf
s-md-slides export deck.md --to png --scale 2
s-md-slides export deck.md --to gif --slide 3 --fps 30
```

Files go next to the deck unless you pass `-o`.

| Format | Writes | Notes |
| --- | --- | --- |
| `html` | `deck.html` | A full presentation in one file. Add `--embed` to put images and other assets inside it, so it works offline and can be emailed. |
| `pdf` | `deck.pdf` | One page per slide, with selectable, searchable text. |
| `png`, `jpeg` | `deck-1.png`, `deck-2.png`, ... | One image per slide, after every build step has played. |
| `gif` | `deck-1.gif`, ... | Each slide's animation, pausing after each click step, looping. |

## Options

| Option | Default | Meaning |
| --- | --- | --- |
| `--to <format>` | required | `html`, `pdf`, `png`, `jpeg` or `gif` |
| `--slide <n>` | all | Only slide `n` (1-based), for image formats |
| `--scale <x>` | 1 | Image size: 1 is the canvas size (1920 x 1080 for 16:9), 2 doubles it. Up to 8. |
| `--quality <q>` | 90 | JPEG quality, 1 to 100 |
| `--fps <n>` | 15 | GIF frames per second, 1 to 60 |
| `--embed` | off | HTML: put every asset inside the file |
| `-o, --out <path>` | next to the deck | Output file, or a folder when exporting several images |

## The HTML presentation

Open the file in any browser.

| Key | Action |
| --- | --- |
| Right, Down, Page Down, Space | Next step or slide |
| Left, Up, Page Up | Previous |
| Home, End | First or last slide |
| F | Full screen |
| P | Presenter view in a second window: current and next slide, notes and a timer |

Swipes work on touch screens, and `deck.html#5` opens slide 5. In right-to-left decks the arrow keys swap. Animations respect the system's reduced-motion setting.

## Images and fonts

Image paths are relative to the deck. Native export (PDF and images) uses the bundled Noto fonts, which cover Latin and Arabic, plus any fonts installed on your system. Keep images in the deck's folder. Exports never load remote images: native export shows a gray box with a `W-MISSING-ASSET` warning, and the HTML presentation's security policy blocks them in the browser.

## Long exports

A progress bar shows in a terminal. Ctrl-C stops at the next page or frame, writes nothing, and exits with code 4. A second Ctrl-C quits at once.

## Exit codes

| Code | Meaning |
| --- | --- |
| 0 | Exported |
| 1 | Exported, but the deck has errors (they are printed) |
| 2 | Bad arguments |
| 3 | A file couldn't be read or written, or rendering failed |
| 4 | Cancelled with Ctrl-C |
