# Book Status

**Current stage:** 0 — Set up the book

**Last updated:** December 4, 2026

**Next action:** Stage 1 — write the complete plan in [`outline.md`](outline.md).

**Authority.** This file is the current state. [`outline.md`](outline.md) is the plan.
[`visuals.md`](visuals.md) is the visual register. The status vocabulary and stage gates are in
[`docs/writing-process.md`](../docs/writing-process.md#13-status-vocabulary).

---

## 1. Stage tracker

|                            Stage | Status                | Evidence                                                                                   | Next gate                                                            |
| -------------------------------: | --------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- |
|            **0** Set up the book | Complete              | The book directory, metadata, overview, genre choice, series position, and scaffold exist. | —                                                                    |
|              **1** Plan the book | Not started           | `outline.md` has a Stage 0 header and placeholder structure.                               | Complete the part, chapter, appendix, visual, data, and budget plan. |
| **2** Seed every manuscript file | Scaffold only         | Introduction, Chapter 1, and Appendix A exist as placeholders.                             | Replace the scaffold with the planned manuscript.                    |
|         **3** Research each unit | Not started           | —                                                                                          | Stage 1 must produce a usable plan first.                            |
|            **4** Draft the prose | Not started           | —                                                                                          | Research must be usable first.                                       |
|      **5** Build the data tables | Not started           | No datasets are registered.                                                                | Plan the tables in Stage 1.                                          |
|        **6** Produce the visuals | No visuals registered | `visuals.md` has no interior rows.                                                         | Register the visual program in Stage 1.                              |
|            **7** Check each unit | Not started           | —                                                                                          | Draft must be complete.                                              |
|         **8** Integrate the book | Not started           | —                                                                                          | Unit checks must be complete.                                        |
|          **9** Build and release | Not started           | —                                                                                          | Integration must be complete.                                        |

---

## 2. Manuscript files

| File                                                           | Title                                     | Status   | Last review | Review scope           | Blockers                        |
| -------------------------------------------------------------- | ----------------------------------------- | -------- | ----------- | ---------------------- | ------------------------------- |
| [`front/00-introduction.md`](front/00-introduction.md)         | Introduction                              | `seeded` | —           | Stage 0 scaffold only. | Replace after the Stage 1 plan. |
| [`body/01-part/00-chapter-1.md`](body/01-part/00-chapter-1.md) | Harm, Duty, and the Software Professional | `seeded` | —           | Stage 0 scaffold only. | Replace after the Stage 1 plan. |
| [`back/00-appendix-a.md`](back/00-appendix-a.md)               | Jurisdiction and Compliance Reference     | `seeded` | —           | Stage 0 scaffold only. | Replace after the Stage 1 plan. |

The optional Preface is not present. The Introduction is `front/00-introduction.md`.

The status vocabulary is `planned`, `seeded`, `researched`, `drafted`, `checked`, `integrated`,
`released`. A substantial later change reopens the affected status.

---

## 3. Data production

| Dataset | Owner | Status | Printed table | Blockers                    |
| ------- | ----- | ------ | ------------- | --------------------------- |
| —       | —     | —      | —             | No data records at Stage 0. |

---

## 4. Visual production

| Visual | Owner | Status | Blockers                        |
| ------ | ----- | ------ | ------------------------------- |
| —      | —     | —      | No interior visuals at Stage 0. |

The marketing cover is not an interior visual. It is recorded in
[`images/cover.md`](images/cover.md) and is excluded from this table.

---

## 5. Series position

- **Book:** 17 of 17.
- **Prerequisites:** Books 09, 11, 12, 14, and 15.
- **Hands to:** The capstone of the series; it refers back to every production book.
- **Integration:** Cross-references name the owning book and chapter; this book does not duplicate
  another volume’s definitions.

---

## 6. Open decisions and blockers

| Item                           | Decision or blocker                                         | Owner  | Next action                                                     |
| ------------------------------ | ----------------------------------------------------------- | ------ | --------------------------------------------------------------- |
| **Full plan**                  | The Stage 1 plan is not written.                            | Author | Fill `outline.md` and run `make check BOOK=book17`.             |
| **Part and chapter count**     | Stage 0 has one scaffold part and one scaffold chapter.     | Author | Estimate the real plan with `make sizing` and paste the budget. |
| **Appendices and back matter** | Stage 0 has one scaffold appendix and no named back matter. | Author | Choose the appendix program and at most one works list.         |
| **Visual program**             | No interior visuals are registered.                         | Author | Register only the visuals that earn their place.                |
| **Data program**               | No datasets are registered.                                 | Author | Plan the tables before drafting them.                           |
| **Cover**                      | No cover asset exists.                                      | Author | Add `images/cover.jpg` before release.                          |
| **Rights**                     | The metadata uses the series copyright line.                | Author | Confirm the rights basis before release.                        |

---

## 7. Change log

| Date             | Change                                             | Stage affected |
| ---------------- | -------------------------------------------------- | -------------- |
| December 4, 2026 | Book directory created and configured for Stage 0. | 0              |
