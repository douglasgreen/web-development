# Programming Languages

_Paradigms, Types, and Implementation._

**Book 5 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Syntax and semantics; parsing; binding and scope; type systems. Object-oriented and functional
paradigms; memory management; interpreters and compilers; concurrency models. Language comparison on
stated dimensions, with small interpreters and targeted examples.

The provisional thesis is: A language is a designed set of tradeoffs. Parsing, scope, types,
evaluation, memory, and concurrency explain the bugs developers meet and the choices architects
make.

## Series position

- **Prerequisites:** Books 01 and 04.
- **Hands to:** Books 11 and 13.
- **Language policy:** Python 3.12+, PHP 8.3+, JavaScript and TypeScript, SQL, and selected compiled
  languages, each with its version and environment stated.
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
make check BOOK=book05
make budget BOOK=book05
make epub BOOK=book05
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
