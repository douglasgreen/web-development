# Distributed Systems

_Coordination, Scale, and Failure._

**Book 16 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Time and ordering; replication; consensus; CAP and PACELC. Caching; queues; load balancing;
microservices; idempotency; distributed transactions. Observability and failure testing.

The provisional thesis is: Distribution makes partial failure normal. Consistency, availability,
latency, and cost are tradeoffs to be designed and measured, not slogans.

## Series position

- **Prerequisites:** Books 06, 07, 08, and 15.
- **Hands to:** The capstone, Book 17.
- **Language policy:** Python 3.12+ for simulations and clients; PHP 8.3+ for service endpoints;
  shell for chaos and network experiments; SQL for replicated data examples.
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
make check BOOK=book16
make budget BOOK=book16
make epub BOOK=book16
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
