# The Web Development Book Series

_An integrated, Kindle-first curriculum for professional web developers._

This repository produces a series, not a single book. Its seventeen instructional books are designed
for self-study by working and aspiring web developers. They form one sequence: each book states its
prerequisites, hands the reader to the next volumes, and cross-references the others instead of
repeating definitions.

The series uses **Python 3.12+** for general programming examples and **PHP 8.3+** for web
programming examples, with SQL, JavaScript and TypeScript, HTML and CSS, shell, and selected C or
assembly excerpts where the subject requires them. The books do not use prefaces.

Every book-specific file lives in its own two-digit directory: [`book01/`](book01/),
[`book02/`](book02/), and so on. The invariant system — the process, sizing, design rules, style,
evidence standards, visual and data workflows, and Kindle requirements — lives at the repository
root in [`docs/`](docs/), [`styles/`](styles/), [`tools/`](tools/), the [`Makefile`](Makefile), and
[`AGENTS.md`](AGENTS.md).

## Books in this repository

Book 01 is at **Stage 1 — Plan the book**, with its full part, chapter, appendix, visual, data, and
budget plan. The other sixteen books remain at **Stage 0 — Set up the book**. Each directory has
metadata, an overview, a genre choice, a series position, a status record, and a scaffold
manuscript; Stage 1 writes the full plan for the remaining books.

|   # | Book                 | Title                                  | Genre       | Prerequisites          |
| --: | -------------------- | -------------------------------------- | ----------- | ---------------------- |
|  01 | [`book01/`](book01/) | Introduction to Computer Science       | Computing   | None                   |
|  02 | [`book02/`](book02/) | Discrete Mathematics                   | Mathematics | Book 01                |
|  03 | [`book03/`](book03/) | Computer Organization and Architecture | Computing   | Book 01                |
|  04 | [`book04/`](book04/) | Algorithms and Data Structures         | Computing   | Books 01–02            |
|  05 | [`book05/`](book05/) | Programming Languages                  | Computing   | Books 01, 04           |
|  06 | [`book06/`](book06/) | Operating Systems                      | Computing   | Book 03                |
|  07 | [`book07/`](book07/) | Computer Networking                    | Computing   | Book 06                |
|  08 | [`book08/`](book08/) | Database Systems                       | Computing   | Books 02, 04           |
|  09 | [`book09/`](book09/) | Human–Computer Interaction and UI/UX   | Computing   | Book 01                |
|  10 | [`book10/`](book10/) | Web Development                        | Computing   | Books 07–09            |
|  11 | [`book11/`](book11/) | Software Engineering                   | Computing   | Books 05, 10           |
|  12 | [`book12/`](book12/) | Data Science and Machine Learning      | Computing   | Books 02, 04, 08       |
|  13 | [`book13/`](book13/) | Software Testing and Quality Assurance | Computing   | Books 10–11            |
|  14 | [`book14/`](book14/) | Web and Application Security           | Computing   | Books 07, 10, 13       |
|  15 | [`book15/`](book15/) | Cloud Computing and DevOps             | Computing   | Books 06–07, 10–11, 14 |
|  16 | [`book16/`](book16/) | Distributed Systems                    | Computing   | Books 06–08, 15        |
|  17 | [`book17/`](book17/) | Legal and Ethical Issues in Computing  | Computing   | Books 09, 11–12, 14–15 |

The curriculum derives from the research plan in [`programming_books.md`](programming_books.md).

## The curriculum

### Stage 1 — Foundations (Books 01–03)

Book 01 teaches programming and problem solving in Python. Book 02 supplies the discrete mathematics
that later books use for proofs, algorithms, data models, and networks. Book 03 connects programs to
the machine: representation, instruction sets, caches, and memory.

### Stage 2 — Core programming and systems (Books 04–08)

Book 04 turns the foundations into algorithms and data structures. Book 05 explains the languages
themselves. Book 06 covers processes, concurrency, and memory. Book 07 follows a request across the
network. Book 08 explains how databases preserve meaning under change.

### Stage 3 — Web and software construction (Books 09–12)

Book 09 covers interaction design and accessibility. Book 10 builds a complete web application
across the request lifecycle, with PHP on the server. Book 11 covers design, delivery, and
maintenance in a team. Book 12 adds measurement, statistics, and machine learning.

### Stage 4 — Production, scale, and security (Books 13–17)

Book 13 turns testing into an evidence discipline. Book 14 covers threat modeling and web security.
Book 15 deploys and operates the system. Book 16 explains coordination and failure across machines.
Book 17 closes the series with privacy, licensing, accessibility, bias, disclosure, and professional
responsibility.

## Series conventions

- **Read in order or by dependency.** Every book’s `outline.md` names its prerequisites and the
  books it hands the reader to. A reader may start later if the prerequisite knowledge is already
  held.
- **One definition, one owner.** A cross-reference names the book and chapter that owns a
  definition. The referring book summarizes the dependency and links to it rather than repeating the
  explanation.
- **Python for general examples, PHP for web examples.** SQL, JavaScript and TypeScript, HTML and
  CSS, shell, and C or assembly appear where the subject requires them. Every listing states its
  version and environment.
- **No prefaces.** Each book begins with its Introduction.
- **Self-study.** Computing and mathematics chapters carry exercises, and every book plans a worked
  answer key.
- **Evidence before assertion.** Performance, correctness, security, usability, and legal claims
  state their model, conditions, and limits.
- **Kindle-first.** Tables, code, diagrams, and notes are designed for a small grayscale screen and
  a reflowable layout.

## Work on one book

`BOOK` selects the book directory. It defaults to the first `bookNN/` directory, which is `book01`.

```bash
make check BOOK=book01       # structural checker, strict
make check-data BOOK=book01  # data records and printed-table parity
make budget BOOK=book01      # body words vs. the outline budget
make epub BOOK=book01        # KDP EPUB 3, without a cover
make pdf BOOK=book01         # PDF proof
make html BOOK=book01        # browser proof
```

`make check`, `make check-data`, `make budget`, and `make budget-check` run over every book when
`BOOK` is not set on the command line. Builds always produce one book at a time; use
`make epub-all`, `make pdf-all`, `make html-all`, or `make all-books` for the whole series.

Build outputs go to `build/<book>/`, which is not committed. The KDP EPUB deliberately omits the
cover; KDP adds the marketing cover during title setup. `make epub-with-cover BOOK=bookNN` produces
a separate edition for wide distribution when `bookNN/images/cover.jpg` exists. See
[`AGENTS.md`](AGENTS.md) for the full command reference and troubleshooting.

## Add another book

Add the next book with:

```bash
make new-book BOOK=book18 TITLE="The Next Book" AUTHOR="Author Name" GENRE=computing
```

The command creates `book18/` with metadata, an outline, a status record, a visual register, a
minimal manuscript, and the data and image directory guides. Then fill the outline, name the book’s
place in the series, and add it to the table above.

## Book directory layout

```text
bookNN/
  README.md         # book overview
  metadata.yaml     # title, subtitle, author, rights, language, genre, cover alt text
  outline.md        # argument, structure, chapter entries, budget, conventions
  status.md         # stage, file status, and blockers
  visuals.md        # map, figure, and image register
  front/            # Introduction (and optional Preface)
  body/NN-part/     # mandatory part directories and chapters
  back/             # appendices first, then named back matter
  data/             # the records behind the tables
  images/           # cover master and publication visual assets
```

Each book is self-contained. The shared system never reads another book’s files, and a book never
stores its content outside its own directory.

## Documentation

| Document                                             | Purpose                                                                                          |
| ---------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| [`AGENTS.md`](AGENTS.md)                             | Development, build, check, and repository instructions.                                          |
| [`book01/README.md`](book01/README.md)               | Book-specific overview (one per book).                                                           |
| [`docs/writing-process.md`](docs/writing-process.md) | The stages from setup to release, with outputs and gates.                                        |
| [`docs/book-design.md`](docs/book-design.md)         | Book structure, parts, chapter modules, length, file naming, and Kindle-first design.            |
| [`docs/sizing.md`](docs/sizing.md)                   | Calibrated part, chapter, Introduction, appendix, and back-matter size estimates.                |
| [`docs/style.md`](docs/style.md)                     | Prose, typography, titles, cross-references, table style, and code/recipe/checklist conventions. |
| [`docs/evidence.md`](docs/evidence.md)               | Source standards, citation notes, quotations, numbers, and ethics, consent, and legal risk.      |
| [`docs/visuals.md`](docs/visuals.md)                 | Visual decisions, register, numbering, production, captions, alt text, rights, and QA.           |
| [`docs/data.md`](docs/data.md)                       | Data records, ledgers, cells, verification, and table assembly.                                  |
| [`docs/kindle.md`](docs/kindle.md)                   | KDP and Kindle requirements, from format and cover to index policy and release.                  |
| [`docs/genres/`](docs/genres/README.md)              | Genre conventions for 29 academic, humanities, trade, and practical genres.                      |

## License

The template and the series text are dedicated to the public domain under
[CC0 1.0 Universal](LICENSE). Third-party images, documents, and quotations keep their own rights;
see [`docs/visuals.md`](docs/visuals.md#8-rights-and-provenance) and
[`docs/evidence.md`](docs/evidence.md).
