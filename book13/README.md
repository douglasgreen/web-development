# Software Testing and Quality Assurance

_From Unit Tests to Production Confidence._

**Book 13 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Test design; unit, integration, and end-to-end testing; TDD; mocking and fixtures. Property-based
and fuzz testing; browser automation; performance and accessibility testing. CI, flaky tests, and
the limits of coverage.

The provisional thesis is: Testing is an evidence discipline. Unit, integration, end-to-end,
property, and exploratory testing answer different questions and must be designed together.

## Series position

- **Prerequisites:** Books 10 and 11.
- **Hands to:** Books 14 and 15.
- **Language policy:** Python 3.12+ with pytest for general examples; PHP 8.3+ with PHPUnit for the
  web application; JavaScript and TypeScript with Playwright for browser tests; shell for CI.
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
make check BOOK=book13
make budget BOOK=book13
make epub BOOK=book13
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
