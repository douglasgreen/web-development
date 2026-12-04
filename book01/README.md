# Introduction to Computer Science

*Programming, Memory, and Problem Solving*

**Book 1 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the book**: its identity, audience, genre, scope, and series position are recorded, while the full plan, chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Python 3 programming: expressions, control flow, functions, collections, files, errors, testing, modules, and a first model of memory and cost. Problem decomposition, debugging, reading documentation, and small projects that connect programs to the machine.

The provisional thesis is: Programming is disciplined problem solving over an explicit machine model. Fluency comes from connecting syntax, control flow, data, memory, and evidence of correctness, not from memorizing a language.

## Series position

- **Prerequisites:** None. This is the series entry point.
- **Hands to:** Books 02, 03, and 04.
- **Language policy:** Python 3.12+ for all general examples; PHP is introduced only in Book 10.
- **Preface:** none. The Introduction is the first manuscript unit.

## Book records

- **Metadata:** [`metadata.yaml`](metadata.yaml).
- **Book plan:** [`outline.md`](outline.md) — overview, provisional structure, budget placeholders, and conventions.
- **Current state:** [`status.md`](status.md) — stage, file status, and blockers.
- **Visual register:** [`visuals.md`](visuals.md) — maps, figures, images, captions, alt text, and rights.
- **Manuscript:** [`front/`](front/), [`body/`](body/), and [`back/`](back/).
- **Data:** [`data/`](data/) — the records behind the tables.
- **Visual assets:** [`images/`](images/) — the cover and publication images.

Build and check this book from the repository root:

```bash
make check BOOK=book01
make budget BOOK=book01
make epub BOOK=book01
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
