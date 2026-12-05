# Computer Networking

_From Packets to Web Requests._

**Book 7 of 17** in the integrated web-development series. The book is at **Stage 0 — Set up the
book**: its identity, audience, genre, scope, and series position are recorded, while the full plan,
chapter program, visuals, data, and budget are written in Stage 1.

## What this book does

Layered models; Ethernet and IP; TCP and UDP; DNS; TLS. HTTP/1.1, HTTP/2, and HTTP/3; WebSockets;
proxies; CDNs; load balancing. Measurement tools and packet-level debugging of real requests.

The provisional thesis is: The web is a stack of protocols with observable boundaries. Debugging and
designing it requires both packet-level evidence and end-to-end reasoning.

## Series position

- **Prerequisites:** Book 06 recommended.
- **Hands to:** Books 10, 14, 15, and 16.
- **Language policy:** Python 3.12+ for packet and HTTP experiments; PHP 8.3+ for the server-side
  request examples; shell for diagnostic tools.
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
make check BOOK=book07
make budget BOOK=book07
make epub BOOK=book07
```

The shared writing system is in [`../docs/`](../docs/) and [`../AGENTS.md`](../AGENTS.md).
