# Computer Organization and Architecture

_From Logic Gates to Running Programs._

**Book 3 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Binary and data representation; digital logic; CPU organization; instruction sets; pipelining.
Caches; virtual memory; I/O; performance measurement; a first look at parallelism. Python
simulations and short C or assembly excerpts that make the machine model observable.

The provisional thesis is: The machine model is not hidden by a high-level language. Understanding
representation, execution, caching, and memory mapping explains performance, portability, and
failure.

## Series position

- **Prerequisites:** Book 01.
- **Hands to:** Books 06 and 16.
- **Language policy:** Python 3.12+ for simulations and measurement scripts; C and selected assembly
  excerpts for the machine model; no PHP in the core examples.
- **Preface:** none. The Introduction is the first manuscript unit.

## Book records

- **Metadata:** [`metadata.yaml`](metadata.yaml).
- **Book plan:** [`outline.md`](outline.md) — overview, provisional structure, budget placeholders,
  and conventions.
- **Current state:** [`status.md`](status.md) — stage, file status, and blockers.
- **Visual register:** [`visuals.md`](visuals.md) — maps, figures, images, captions, alt text, and
  rights.
- **Manuscript:** [`front/`](front/), [`body/`](body/), and [`back/`](back/).
- **Data:** [`data/`](data/) — the records behind the tables.
- **Visual assets:** [`images/`](images/) — the cover and publication images.

Build and check this book from the repository root:

```bash
make check BOOK=book03
make budget BOOK=book03
make epub BOOK=book03
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
