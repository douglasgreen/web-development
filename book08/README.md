# Database Systems

_Modeling, Queries, and Transactions._

**Book 8 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Relational model; SQL; normalization; indexes; query planning. Transactions and ACID; isolation
levels; replication basics; NoSQL families; data modeling. PostgreSQL and SQLite, with Python DB-API
and PHP PDO access examples.

The provisional thesis is: Relational modeling, SQL, indexes, transactions, and concurrency control
are one design problem: preserving meaning while data changes.

## Series position

- **Prerequisites:** Books 02 and 04.
- **Hands to:** Books 10, 12, and 16.
- **Language policy:** SQL on PostgreSQL and SQLite; Python 3.12+ with a DB-API driver; PHP 8.3+
  with PDO for the web examples.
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
make check BOOK=book08
make budget BOOK=book08
make epub BOOK=book08
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
