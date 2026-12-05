# Algorithms and Data Structures

_Analysis and Implementation._

**Book 4 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Arrays, lists, stacks, queues, hash tables, trees, heaps, and graphs. Sorting, searching, selection,
dynamic programming, and greedy methods. Asymptotic and amortized analysis; implementation, testing,
and measurement in Python.

The provisional thesis is: A data structure is a contract about cost and behavior. Complexity
analysis and implementation belong together; neither an asymptotic claim nor a passing test is
enough on its own.

## Series position

- **Prerequisites:** Books 01 and 02.
- **Hands to:** Books 05, 08, 12, and 16.
- **Language policy:** Python 3.12+ for implementations and benchmarks; targeted PHP examples show
  the same structures in a web request where the cost matters.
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
make check BOOK=book04
make budget BOOK=book04
make epub BOOK=book04
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
