# Legal and Ethical Issues in Computing

_Privacy, Responsibility, and Trust._

**Book 17 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Privacy law in the GDPR and CCPA; data protection; open-source licensing and intellectual property.
Accessibility law; algorithmic bias and AI ethics; dark patterns; breach notification. Professional
responsibility, escalation, and case studies.

The provisional thesis is: Compliance is a floor, not a substitute for ethics. Developers need to
recognize privacy, licensing, accessibility, bias, security-disclosure, and dark-pattern issues
before they become incidents.

## Series position

- **Prerequisites:** Books 09, 11, 12, 14, and 15.
- **Hands to:** The capstone of the series; it refers back to every production book.
- **Language policy:** Policy and case examples rather than production code; short Python and PHP
  excerpts only where a technical decision needs to be made concrete.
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
make check BOOK=book17
make budget BOOK=book17
make epub BOOK=book17
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
