# Software Engineering

_Design, Delivery, and Maintenance._

**Book 11 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Requirements; modular design; design principles and patterns; architecture. Git workflows; code
review; documentation; agile and lean practice; estimation; technical debt. Open source,
maintenance, and team conventions.

The provisional thesis is: Engineering is the management of change under uncertainty. Architecture,
version control, testing, review, documentation, and process exist to make change safe.

## Series position

- **Prerequisites:** Books 05 and 10.
- **Hands to:** Books 13, 15, and 17.
- **Language policy:** Python 3.12+ and PHP 8.3+ for code examples; Git and shell for workflow
  examples; the principles are language-neutral unless a listing states otherwise.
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
make check BOOK=book11
make budget BOOK=book11
make epub BOOK=book11
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
