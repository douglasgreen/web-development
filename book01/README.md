# Introduction to Computer Science

_Programming, Memory, and Problem Solving._

**Book 1 of 17** in the integrated web-development series. The book is at **Stage 1 — Plan the
book**: the full plan, chapter program, appendices, visual register, data register, and budget are
written. Stage 2 seeds the manuscript files.

## What this book does

The book teaches Python 3 programming and the problem-solving habits behind it: expressions, control
flow, functions, collections, modules, files, errors, testing, memory and aliasing, a first model of
cost, debugging, refactoring, and a capstone project. It is written for readers with no prior
programming experience who are comfortable with a computer and a terminal.

The thesis is: programming is disciplined problem solving over an explicit machine model. Fluency
comes from connecting syntax, control flow, data, memory, and evidence of correctness, not from
memorizing a language.

## Plan at a glance

- **Length:** 30 chapters in 7 parts, with a 10,000-word Introduction.
- **Capstone:** a small reading log built across Chapters 28–30.
- **Appendices:** A, Python language and standard-library reference; B, command-line and tooling
  guide; C, worked exercise answers.
- **Back matter:** glossary and further reading.
- **Visuals:** seven original figures.
- **Tables:** nine display tables supported by six data records.
- **Budget:** 297,500 body words and 605 text pages at 500 words per text page.
- **Preface:** none. The Introduction is the first manuscript unit.

## Series position

- **Prerequisites:** None. This is the series entry point.
- **Hands to:** Books 02, 03, and 04.
- **Language policy:** Python 3.12+ for all general examples; PHP is introduced only in Book 10.
- **Preface:** none. The Introduction is the first manuscript unit.

## Book records

- **Metadata:** [`metadata.yaml`](metadata.yaml).
- **Book plan:** [`outline.md`](outline.md) — overview, parts, chapters, appendices, back matter,
  visuals, data, budget, and conventions.
- **Current state:** [`status.md`](status.md) — stage, file status, production status, and blockers.
- **Visual register:** [`visuals.md`](visuals.md) — seven figures with claims, captions, alt text,
  assets, rights, and status.
- **Manuscript:** [`front/`](front/), [`body/`](body/), and [`back/`](back/).
- **Data:** [`data/`](data/) — the records behind the tables, planned in Stage 5.
- **Visual assets:** [`images/`](images/) — the cover and publication images.

Build and check this book from the repository root:

```bash
make check BOOK=book01
make budget BOOK=book01
make epub BOOK=book01
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
