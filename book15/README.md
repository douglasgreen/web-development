# Cloud Computing and DevOps

_Deploying, Operating, and Observing Systems._

**Book 15 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Linux and shell; containers; orchestration; cloud primitives; infrastructure as code. CI/CD; CDNs;
serverless; configuration and secrets. Monitoring, logging, and tracing; SLOs; cost; disaster
recovery.

The provisional thesis is: Deployment is a socio-technical system. Infrastructure as code,
containers, CI/CD, observability, and incident practice make change routine and failure visible.

## Series position

- **Prerequisites:** Books 06, 07, 10, 11, and 14.
- **Hands to:** Books 16 and 17.
- **Language policy:** Linux shell and Python 3.12+ for automation; PHP 8.3+ for the deployed
  application; Docker, YAML, and Terraform examples; cloud commands pinned to a named provider and
  date.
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
make check BOOK=book15
make budget BOOK=book15
make epub BOOK=book15
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
