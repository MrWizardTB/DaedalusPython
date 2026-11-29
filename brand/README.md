# Daedalus Python: brand

Version 2 identity. Generated with the VectorCraft CLI by
`DaedalusIDEs/scripts/brand/make-brand.py`; the `.vectorcraft` files in
`source/` open in VectorCraft for editing.

![banner](banner.png)

## Mark

A labyrinth **D**: Daedalus built the labyrinth. One stroke runs from the
entrance (the gap at the bottom left) through two rings to the centre dot.
The 16 and 32 px icons use a single ring so the shape survives at that size.

| File | Use |
|---|---|
| `icon.svg`, `icon-<n>.png`, `icon.ico` | app icon (also in `packaging/icons/`) |
| `mark.svg` | the mark on its own, in the edition colours |
| `mark-mono.svg` | one-colour mark (`#1E1F22`) for print or light UIs |
| `logo.svg` / `logo.png` | mark + wordmark, for dark backgrounds |
| `logo-light.svg` / `logo-light.png` | mark + wordmark, for light backgrounds |
| `banner.png` | README and social banner, 1280×640 |
| `source.jpg` | the edition image (the Parthenon) |

Keep clear space around the mark of at least the width of its dot ring.
Don't recolour the mark outside the palette, add effects, or set the
wordmark in another typeface.

## Colour

| Role | Hex |
|---|---|
| Ink (tile, image shadows) | `#0A1684` |
| Marble (mark, wordmark, image lights) | `#FBE494` |
| Accent (centre dot, UI accent in `packaging/editions.tsv`) | `#F5D76E` |

The image is a two-tone halftone of the Parthenon, ink to marble.

## Type

- Wordmark: **Noto Serif Display**, "DAEDALUS" in Regular with wide tracking
  (+220), the edition name in Bold. The SVGs have the text as outlines, so the
  font isn't needed to use them.
- Taglines: **Noto Sans**. In the app the UI font stays Inter.

Tagline: *An IDE for Python*.
