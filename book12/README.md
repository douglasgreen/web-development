# Data Science and Machine Learning

_Evidence, Models, and Decisions._

**Book 12 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Probability and statistics; data cleaning; visualization; experiment design and A/B testing.
Regression, classification, and clustering; evaluation; bias; feature engineering; neural-network
basics. Deployment and integration of models into web applications.

The provisional thesis is: Applied data science is measurement, modeling, and uncertainty. Machine
learning is useful only when the data, evaluation, and decision context are specified.

## Series position

- **Prerequisites:** Books 02, 04, and 08.
- **Hands to:** Books 14 and 17.
- **Language policy:** Python 3.12+ with NumPy, pandas, and scikit-learn for analysis; SQL for data
  access; PHP 8.3+ for serving a model inside a web application.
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
make check BOOK=book12
make budget BOOK=book12
make epub BOOK=book12
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
