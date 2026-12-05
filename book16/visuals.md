# Visual Register

**Status:** No interior visuals are registered. The visual program is a Stage 1 decision. The
marketing cover is recorded separately in [`images/cover.md`](images/cover.md).

**Authority.** This file is the book-specific register of maps, figures, and images. The invariant
visual system is [`docs/visuals.md`](../docs/visuals.md). The book plan is
[`outline.md`](outline.md). Data tables are recorded in the outline and in [`data/`](data/).

**Rule.** No map, figure, or image enters a part, chapter, appendix, or named back-matter file
without a row here. The marketing cover is outside this register.

---

## 1. Register

| ID  | Display | Type | Owner | Title | Claim | Coverage | Source keys | Rights | Asset | Caption | Alt | Status | Blocker                         |
| --- | ------- | ---- | ----- | ----- | ----- | -------- | ----------- | ------ | ----- | ------- | --- | ------ | ------------------------------- |
| —   | —       | —    | —     | —     | —     | —        | —           | —      | —     | —       | —   | —      | No interior visuals registered. |

### Field guide

| Field         | Meaning                                                                |
| ------------- | ---------------------------------------------------------------------- |
| `ID`          | Stable planning ID, for example `ch08-map-01`. Never reuse it.         |
| `Display`     | Printed number, for example `Map 5`, `Figure 2`, `Image 3`.            |
| `Type`        | `map`, `figure`, `image`, `diagram`, `chart`, or `facsimile`.          |
| `Owner`       | Owning part, chapter, appendix, or named back-matter file and section. |
| `Title`       | Short display title.                                                   |
| `Claim`       | The argument the visual supports, in one sentence.                     |
| `Coverage`    | Geographic extent, period, and observation dates.                      |
| `Source keys` | Note keys or production source keys for the data or object.            |
| `Rights`      | Rights basis, license, permission status, and required credit.         |
| `Asset`       | Publication asset path, for example `images/maps/map-05.png`.          |
| `Caption`     | The approved caption text.                                             |
| `Alt`         | The approved alt text, 140 characters or fewer.                        |
| `Status`      | `planned`, `sourced`, `produced`, or `verified`.                       |
| `Blocker`     | The next unresolved production or rights issue.                        |

---

## 2. Adding a visual

1. Apply the six-question test in
   [`docs/visuals.md`](../docs/visuals.md#2-does-the-visual-earn-its-place).
2. Add a row here with the ID, display number, owner, claim, coverage, source, rights, asset path,
   caption, alt text, status, and blocker.
3. Put the editable master in `images/source/` and the publication asset in the correct subfolder.
4. Add the HTML figure block to the manuscript with the caption, source line, credit, and alt text.
5. Test at 3.5 inches and in grayscale. Build the EPUB and PDF and inspect the rendered page.
6. Update the row to `verified` only when the caption, alt text, rights, source line, and rendered
   check are complete.
