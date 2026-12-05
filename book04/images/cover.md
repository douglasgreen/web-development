# Cover production record

**Status:** Planned. This book ships without a cover image.

`visuals.md` records interior maps, figures, and images. This file is the cover's production and
rights record; the cover is not counted as an interior visual.

Add `cover.jpg` to this directory and fill in this record before release.

## Master asset

- **File:** `cover.jpg`
- **Dimensions:** 1,600 × 2,560 pixels
- **Aspect ratio:** 1.6:1
- **Color:** RGB, sRGB
- **Resolution:** 300 PPI
- **Format:** JPEG
- **Rights basis:** [commission, license, public domain, or generator terms]

## Build derivative

`make cover BOOK=book04` writes an 80% JPEG derivative to `build/book04/images/cover.jpg`. The 100%
master is the KDP marketing-cover upload.

## EPUB policy

- `make epub BOOK=book04` produces the KDP EPUB without a cover.
- `make epub-with-cover BOOK=book04` produces a separate wide-distribution EPUB with the cover when
  `images/cover.jpg` exists.
- The cover alt text comes from `metadata.yaml` (`cover-image-alt`).
