# Web Development

_Frontend, Backend, and the Request Lifecycle._

**Book 10 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

HTML, CSS, JavaScript, and TypeScript; DOM and components; client state. HTTP; REST and GraphQL;
server-side rendering; PHP backend; forms, cookies, sessions, and authentication. Error handling,
performance, and deployment basics.

The provisional thesis is: A web application is one request lifecycle across browser, network,
server, database, and cache. Competence is the ability to trace and change that lifecycle end to
end.

## Series position

- **Prerequisites:** Books 07, 08, and 09.
- **Hands to:** Books 11, 13, 14, and 15.
- **Language policy:** PHP 8.3+ for the server-side application; JavaScript and TypeScript for the
  browser; HTML and CSS; SQL via PostgreSQL; Python 3.12+ for tooling and tests.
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
make check BOOK=book10
make budget BOOK=book10
make epub BOOK=book10
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
