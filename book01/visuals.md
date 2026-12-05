# Visual Register

**Status:** Stage 1 register complete. Seven original interior figures are planned and registered.
All are `planned`; none has a publication asset yet. The marketing cover is recorded separately in
[`images/cover.md`](images/cover.md).

**Authority.** This file is the book-specific register of maps, figures, and images. The invariant
visual system is [`docs/visuals.md`](../docs/visuals.md). The book plan is
[`outline.md`](outline.md). Data tables are recorded in the outline and in [`data/`](data/).

**Rule.** No map, figure, or image enters a part, chapter, appendix, or named back-matter file
without a row here. The marketing cover is outside this register.

---

## 1. Register

| ID               | Display  | Type    | Owner      | Title                                            | Claim                                                                                                               | Coverage                                                                                  | Source keys             | Rights                                                                                  | Asset                          | Caption                                                                                                                                                                                                                                         | Alt                                                                                                                           | Status  | Blocker                                                                            |
| ---------------- | -------- | ------- | ---------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ----------------------- | --------------------------------------------------------------------------------------- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ------- | ---------------------------------------------------------------------------------- |
| `ch02-figure-01` | Figure 1 | diagram | Ch. 2, §3  | From source text to a running computation        | A Python program passes through source, bytecode, and interpreter states; each stage has its own failure modes.     | Python 3.12+ and CPython 3.12–3.14; no geographic extent.                                 | `ch02-figure-01-source` | Original diagram; author-owned; no third-party content; credit “Drawn for this volume.” | `images/figures/figure-01.png` | Figure 1. From source text to a running computation. A source file is parsed and compiled to bytecode, which the CPython interpreter evaluates against objects in memory. The dashed path marks the REPL, which compiles each input separately. | Diagram: source file and REPL feed a compiler, then bytecode, then the CPython interpreter and objects in memory.             | planned | Draw and test at 3.5 in; confirm the labels for CPython 3.12–3.14.                 |
| `ch11-figure-01` | Figure 2 | diagram | Ch. 11, §2 | Call stack frames for nested calls               | Each call creates a frame with its own local names; the stack explains scope, tracebacks, and recursion.            | Python 3.12+; a three-function example; no geographic extent.                             | `ch11-figure-01-source` | Original diagram; author-owned; no third-party content; credit “Drawn for this volume.” | `images/figures/figure-02.png` | Figure 2. Call stack frames for `main()` calling `outer()`, which calls `inner()`. Each frame holds its own arguments and locals; the active frame is at the top.                                                                               | Diagram of three stacked call frames, main, outer, and inner, each with its own local names and a return path.                | planned | Draw and test at 3.5 in; verify the frame labels and return arrows.                |
| `ch18-figure-01` | Figure 3 | diagram | Ch. 18, §3 | A package, its modules, and the import graph     | Imports form a directed graph; package boundaries and import direction determine initialization order and coupling. | Python 3.12+; a small example package; no geographic extent.                              | `ch18-figure-01-source` | Original diagram; author-owned; no third-party content; credit “Drawn for this volume.” | `images/figures/figure-03.png` | Figure 3. A small package and its import graph. Arrows point from importer to imported module; `__main__` is the entry point, and the package’s internal modules do not import it back.                                                         | Diagram of a small package with main, cli, and core modules; arrows show the import direction.                                | planned | Draw and test at 3.5 in; verify the module names against the Chapter 18 listing.   |
| `ch25-figure-01` | Figure 4 | diagram | Ch. 25, §1 | Names, objects, and references                   | Assignment binds a name to an object; two names can refer to the same mutable object.                               | Python 3.12+; a list example; no geographic extent.                                       | `ch25-figure-01-source` | Original diagram; author-owned; no third-party content; credit “Drawn for this volume.” | `images/figures/figure-04.png` | Figure 4. Names and objects. `a` and `b` are separate names bound to the same list object; mutating the object through either name is visible through the other.                                                                                | Diagram: two name boxes, a and b, both point to one list object containing 1, 2, and 3.                                       | planned | Draw and test at 3.5 in; verify the object and name labels.                        |
| `ch25-figure-02` | Figure 5 | diagram | Ch. 25, §4 | Shallow and deep copies of nested lists          | A shallow copy shares nested objects; a deep copy duplicates them, and the difference changes mutation behavior.    | Python 3.12+; `copy.copy` and `copy.deepcopy`; no geographic extent.                      | `ch25-figure-02-source` | Original diagram; author-owned; no third-party content; credit “Drawn for this volume.” | `images/figures/figure-05.png` | Figure 5. Shallow versus deep copy. The shallow copy creates a new outer list but shares the inner lists; the deep copy creates new inner lists as well.                                                                                        | Diagram comparing a shallow copy, which shares inner lists, with a deep copy, which duplicates them.                          | planned | Draw and test at 3.5 in; verify the shared and copied links.                       |
| `ch26-figure-01` | Figure 6 | chart   | Ch. 26, §2 | How linear, quadratic, and logarithmic work grow | As input size grows, the dominant term determines cost; constants matter mainly at small sizes.                     | Illustrative operation counts for n = 1 to 10,000; not a benchmark; no geographic extent. | `ch26-figure-01-source` | Original chart; author-owned; no third-party content; credit “Drawn for this volume.”   | `images/figures/figure-06.png` | Figure 6. Growth of linear, quadratic, and logarithmic work from n = 1 to 10,000. The vertical axis is operations on a logarithmic scale; the curves are illustrative counts, not measurements.                                                 | Line chart on log axes showing logarithmic, linear, and quadratic growth as input size increases to 10,000.                   | planned | Draw and test at 3.5 in; verify the axis labels, scale, and grayscale line styles. |
| `ch28-figure-01` | Figure 7 | diagram | Ch. 28, §4 | Capstone architecture and data flow              | The reading log separates the command line, domain logic, and storage so each boundary can be tested independently. | The capstone `readinglog` program; Python 3.12+; no geographic extent.                    | `ch28-figure-01-source` | Original diagram; author-owned; no third-party content; credit “Drawn for this volume.” | `images/figures/figure-07.png` | Figure 7. The capstone architecture. The CLI parses commands and formats output; the service applies reading-log rules; storage reads and writes CSV or JSON; the model defines the record.                                                     | Diagram of the reading log capstone: CLI calls service, service uses model and storage, storage reads and writes a data file. | planned | Draw and test at 3.5 in; verify the module names against the Chapter 28 design.    |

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

## 2. Production plan

1. **Figure 1.** Draw the source-to-computation pipeline; keep the REPL and script paths visually
   distinct; use tone and line style, not color. Test at 3.5 inches.
2. **Figure 2.** Draw three stacked frames for `main()`, `outer()`, and `inner()`; label the local
   names and the return path. Test the labels at the smallest supported size.
3. **Figure 3.** Draw the `readinglog/` package and its import arrows; keep the module count at five
   plus `__main__`. Test the arrow direction and the package boundary.
4. **Figure 4.** Draw two names bound to one list object; show mutation through both names. Test in
   grayscale.
5. **Figure 5.** Draw the shallow and deep copy side by side as two vertically stacked panels, each
   standing alone. Test the shared and copied links.
6. **Figure 6.** Plot illustrative operation counts with a log scale, direct labels, and distinct
   line styles. Record the generating script in `images/source/`; do not present the chart as a
   benchmark.
7. **Figure 7.** Draw the CLI, service, model, and storage boundaries and the data flow. Test the
   module names against the Chapter 28 design and the Chapter 29 implementation.

All figures are produced with deterministic tools, not generative image models. Editable masters go
in `images/source/`; publication assets go in `images/figures/`. Captions, source lines, and alt
text live in the manuscript HTML, not in the image.

---

## 3. Adding a visual

1. Apply the six-question test in
   [`docs/visuals.md`](../docs/visuals.md#2-does-the-visual-earn-its-place).
2. Add a row here with the ID, display number, owner, claim, coverage, source, rights, asset path,
   caption, alt text, status, and blocker.
3. Put the editable master in `images/source/` and the publication asset in the correct subfolder.
4. Add the HTML figure block to the manuscript with the caption, source line, credit, and alt text.
5. Test at 3.5 inches and in grayscale. Build the EPUB and PDF and inspect the rendered page.
6. Update the row to `verified` only when the caption, alt text, rights, source line, and rendered
   check are complete.
