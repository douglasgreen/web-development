# Discrete Mathematics

_Logic, Proof, and Structures for Computing._

**Book 2 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Propositional and predicate logic; proof methods; sets, relations, and functions. Induction and
recursion; counting and combinatorics; graphs and trees; modular arithmetic; discrete probability.
Applications to specifications, programs, data models, and network reasoning, with Python
computations where they clarify a definition.

The provisional thesis is: Discrete mathematics is the working language of software correctness.
Logic, sets, relations, induction, graphs, and counting become practical when each is tied to a
program, a data model, or a network.

## Series position

- **Prerequisites:** Book 01 or equivalent programming experience.
- **Hands to:** Books 04, 08, 12, and 16.
- **Language policy:** Python 3.12+ for computations and small proofs by exhaustion; PHP only where
  a web data model illustrates a discrete structure.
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
make check BOOK=book02
make budget BOOK=book02
make epub BOOK=book02
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
