# Operating Systems

_Processes, Memory, and Concurrency._

**Book 6 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

OS structure; processes and threads; scheduling; synchronization; deadlock. Virtual memory; file
systems; I/O; system calls; Linux examples; containers as OS features. Measurement and debugging of
concurrent and resource-constrained programs.

The provisional thesis is: Processes, threads, scheduling, virtual memory, files, and system calls
are the substrate of every server. Concurrency bugs are design and specification problems, not
accidents.

## Series position

- **Prerequisites:** Book 03 or equivalent architecture knowledge.
- **Hands to:** Books 07, 15, and 16.
- **Language policy:** Python 3.12+ for process and concurrency experiments; POSIX shell for system
  work; short C excerpts for system-call and memory examples; PHP only as a server-process case
  study.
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
make check BOOK=book06
make budget BOOK=book06
make epub BOOK=book06
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
