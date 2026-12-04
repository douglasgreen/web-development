# Images

This directory holds the cover and the book's visual assets. The visual system
is in [`docs/visuals.md`](../../docs/visuals.md); this file is the directory
guide.

## Layout

```text
images/
  cover.jpg                 # marketing cover master (not included in the template)
  cover.md                  # cover production record
  source/                   # editable masters, source scans, chart scripts
  maps/                     # publication map assets
  figures/                  # publication chart and figure assets
  photos/                   # publication photographs and facsimiles
```

Create `source/`, `maps/`, `figures/`, and `photos/` when the first asset needs
them. Keep the editable master and the publication asset paired by name:
`source/map-05.svg` and `maps/map-05.png`.

## The cover

- The marketing cover master is `images/cover.jpg`; the production record is
  `images/cover.md`.
- The cover is not an interior visual and is not counted in `visuals.md`.
- The KDP EPUB omits the cover; KDP adds the marketing cover during title setup.
- `make epub-with-cover BOOK=book03` embeds the cover for wide distribution.
- `make html BOOK=book03` and `make pdf BOOK=book03` include a cover page when `images/cover.jpg` exists.

## Adding a visual

1. Apply the six-question test in [`docs/visuals.md`](../../docs/visuals.md#2-does-the-visual-earn-its-place).
2. Add a row to [`visuals.md`](../visuals.md).
3. Put the editable master in `source/` and the publication asset in `maps/`,
   `figures/`, or `photos/`.
4. Add the HTML figure block to the manuscript with the caption, source line,
   credit, and alt text.
5. Test at 3.5 inches and in grayscale.
