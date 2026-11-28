# ARIS: Arabian Nights in Space

A dark Obsidian theme of void-indigo, brass and gold, with fractal filigree and ship-terminal callouts. ARIS is a fan-made theme built for running a *Coriolis: The Third Horizon* campaign vault, and it works just as well for any science-fantasy notes.

> ARIS is an unofficial fan project. It is not affiliated with or endorsed by Free League Publishing. *Coriolis* and *The Third Horizon* are trademarks of their respective owners.

![ARIS: Full background, Vivid colors](screenshots/cover.png)

## Features

- **Palette:** deep indigo void, brass, amber and gold accents, warm parchment body text.
- **Fractals:** an original Mandelbrot spiral (from the set's "seahorse valley") sits in the corner of each note. H1 headings get thin gold filigree lines above and below, rendered from the antenna of the Mandelbrot set. H2 headings get a single, shorter line.
- **Fonts:** Cinzel for headings, plus your choice of Literata (book serif) or Atkinson Hyperlegible (high-readability sans) for body text. All fonts are embedded, so the theme works offline and makes no network requests.
- **Callouts:** every callout is an angular ship-terminal panel. ARIS adds custom types:
  - `[!terminal]` for ship's computer readouts
  - `[!transmission]` for incoming messages
  - `[!icon]` (or `[!prayer]`) for prayers
  - `[!dark-between]` for the uncanny
- **The nine Icons:** original emblems, used two ways.
  - As callouts: `[!lady-of-tears]`, `[!dancer]`, `[!gambler]`, `[!merchant]`, `[!deckhand]`, `[!traveler]`, `[!messenger]`, `[!judge]`, `[!faceless]`
  - As a whole-note theme: add `cssclasses: icon-dancer` (etc.) to a note's properties. The emblem appears as a badge in the corner, and H2/H3 headings and quotes take that Icon's color.
- **Readability choices:**
  - Teal means "link" and nothing else.
  - Links to notes you haven't written yet are a soft terracotta with a dotted underline.
  - Body text is a softened parchment.
- **Plugin support:** the Admonition plugin's blocks are restyled to match the callouts.

## Options

Install the [Style Settings](https://github.com/mgmeyers/obsidian-style-settings) plugin to get an **ARIS** settings panel:

| Setting | Choices | Default |
|---|---|---|
| Background | **Full** (spiral, corner glows, sidebar star pattern) or **Clean** (flat) | Full |
| Color intensity | **Vivid** or **Calm** (low contrast, for long reading sessions) | Vivid |
| Body font | **Literata** or **Atkinson Hyperlegible** | Literata |
| Brighter italics | on / off | off |
| Fractal backdrop dimming | slider | 0.45 |

Without Style Settings, ARIS uses the defaults.

### Screenshots

| Full + Vivid + Literata | Full + Vivid + Atkinson Hyperlegible |
|---|---|
| ![Full + Vivid](screenshots/full-vivid.png) | ![Full + Vivid + Hyperlegible](screenshots/full-vivid-hyperlegible.png) |
| **Clean + Calm + Literata** | **Clean + Calm + Atkinson Hyperlegible** |
| ![Clean + Calm](screenshots/clean-calm.png) | ![Clean + Calm + Hyperlegible](screenshots/clean-calm-hyperlegible.png) |

Suggested combinations:
- **Full + Vivid + Literata:** the complete look.
- **Clean + Calm + Atkinson Hyperlegible + Brighter italics:** the long-reading setup.

## Notes

- ARIS is designed for **dark mode**. Light mode has only partial styling.
- Body text size follows Obsidian's own **Settings → Appearance → Font size**. 15 to 16 is recommended.

## Installation

**From Obsidian (once listed):** Settings → Appearance → Themes → Manage, then search for **ARIS**.

**Manually:**
1. Download `theme.css` and `manifest.json` from the latest [release](../../releases).
2. Put them in `<your vault>/.obsidian/themes/ARIS/`.
3. Select **ARIS** in Settings → Appearance → Themes.

## Credits and License

- Theme, fractal renders and Icon emblems by Mufasa. MIT License; see [LICENSE](LICENSE).
- Fonts are Cinzel, Literata, Atkinson Hyperlegible and Alegreya Sans, all under the SIL Open Font License 1.1; see [FONT-LICENSES.md](FONT-LICENSES.md).
