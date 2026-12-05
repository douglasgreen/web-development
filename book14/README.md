# Web and Application Security

_Threats, Defenses, and Evidence._

**Book 14 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Threat modeling; cryptography and TLS; authentication and authorization. OAuth, OIDC, and JWT;
sessions; CORS and CSRF; XSS; SQL injection; SSRF; file upload. Secrets, dependency risk, secure
headers, logging, incident response, and the OWASP Top 10.

The provisional thesis is: Security is threat modeling plus defense in depth plus verification. The
OWASP classes are symptoms of deeper design failures in trust boundaries, input handling, and
authority.

## Series position

- **Prerequisites:** Books 07, 10, and 13.
- **Hands to:** Books 15 and 17.
- **Language policy:** PHP 8.3+ for the vulnerable and fixed server examples; JavaScript and
  TypeScript for browser-side controls; Python 3.12+ for analysis and test tooling; shell for TLS
  and header inspection.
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
make check BOOK=book14
make budget BOOK=book14
make epub BOOK=book14
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
