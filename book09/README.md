# Human–Computer Interaction and UI/UX

_Designing for Use and Access._

**Book 9 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Perception and cognition; interaction models; information architecture; responsive layout; design
systems. Accessibility: WCAG, ARIA, keyboard use, and screen-reader behavior. Usability testing and
ethical interaction patterns.

The provisional thesis is: Usability and accessibility are measurable properties of an interaction,
not decoration. Evidence from users, standards, and testing drives design decisions.

## Series position

- **Prerequisites:** Book 01.
- **Hands to:** Books 10, 11, and 17.
- **Language policy:** HTML, CSS, and JavaScript or TypeScript for interface examples; PHP 8.3+ for
  server-rendered forms and accessibility states; screen-reader and browser tools for testing.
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
make check BOOK=book09
make budget BOOK=book09
make epub BOOK=book09
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
