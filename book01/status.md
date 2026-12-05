# Book Status

**Current stage:** 1 — Plan the book (complete). **Next stage:** 2 — Seed every manuscript file.

**Last updated:** December 4, 2026

**Next action:** Seed the 50-file manifest from [`outline.md`](outline.md): replace the Introduction
and Appendix A scaffolds, create the 48 planned files, remove the superseded Chapter 1 scaffold,
then run `make check BOOK=book01`.

**Authority.** This file is the current state. [`outline.md`](outline.md) is the plan.
[`visuals.md`](visuals.md) is the visual register. The status vocabulary and stage gates are in
[`docs/writing-process.md`](../docs/writing-process.md#13-status-vocabulary).

---

## 1. Stage tracker

|                            Stage | Status      | Evidence                                                                                                                                                                          | Next gate                                                                                         |
| -------------------------------: | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
|            **0** Set up the book | Complete    | Metadata, overview, genre choice, series position, and scaffold exist.                                                                                                            | —                                                                                                 |
|              **1** Plan the book | Complete    | `outline.md` has the full part, chapter, appendix, back-matter, visual, data, and budget plan; `visuals.md` has seven register rows; this status record lists every planned file. | Stage 2 seeds the files.                                                                          |
| **2** Seed every manuscript file | Not started | The Stage 0 Introduction and Appendix A scaffolds exist; the superseded Chapter 1 scaffold also remains. The 48 planned files do not exist.                                       | Create every planned file with its outline entry and architecture; pass `make check BOOK=book01`. |
|         **3** Research each unit | Not started | —                                                                                                                                                                                 | Stage 2 must produce the complete seeded manifest first.                                          |
|            **4** Draft the prose | Not started | —                                                                                                                                                                                 | Research must be usable first.                                                                    |
|      **5** Build the data tables | Not started | Six data records are planned; none exists.                                                                                                                                        | Build the contracts, ledgers, cells, and checks for the nine display tables.                      |
|        **6** Produce the visuals | Not started | Seven register rows, all `planned`; no publication asset exists.                                                                                                                  | Produce and verify the seven figures.                                                             |
|            **7** Check each unit | Not started | —                                                                                                                                                                                 | Draft must be complete.                                                                           |
|         **8** Integrate the book | Not started | —                                                                                                                                                                                 | Unit checks must be complete.                                                                     |
|          **9** Build and release | Not started | —                                                                                                                                                                                 | Integration must be complete.                                                                     |

**Stage 1 check record (December 4, 2026).** `python3 tools/check_book.py --root book01` reports **0
errors and 120 warnings**. Every warning is `outline-link-missing` or `outline-extra-entry` for a
planned manuscript file or part directory that Stage 2 creates; none is a manuscript defect.
`python3 tools/check_budget.py --root book01` reports **0 errors and 11 planning warnings**: the
Stage 0 scaffolds are far below their planned targets, and the part-introduction, part-conclusion,
and back-matter aggregates have no files yet. `python3 tools/check_data.py --root book01` passes
with 0 datasets. Strict `make check` is expected to fail until Stage 2 seeds the manifest; that is
the Stage 2 gate, not a Stage 1 failure.

| Stage 1 exit-check item                            | Result                                                                                            |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| Every planned manuscript file has an outline entry | **Pass.** The manifest has 50 rows, and every path is named in the outline.                       |
| Part, chapter, and appendix counts are fixed       | **Pass.** 7 parts, 30 chapters, Appendices A–C.                                                   |
| Named back matter is chosen                        | **Pass.** Glossary and further reading; one works-list form.                                      |
| Budget reconciles with the sizing estimate         | **Pass.** 297,500 body words and 605 text pages from the estimator.                               |
| Every visual and display table has an owner        | **Pass.** 7 figures and 9 tables in 6 data records.                                               |
| Genre-required modules are reflected               | **Pass.** The standard computing set is applied to every chapter; omissions are recorded in §1.6. |

---

## 2. Manuscript files

The table lists every planned file. `planned` means the file is in the outline but does not exist
yet; `seeded` means a Stage 0 scaffold exists and will be replaced. Paths are shown in code font
until the file exists.

| File                                   | Title                                                 | Status    | Last review | Review scope           | Blockers                                                                  |
| -------------------------------------- | ----------------------------------------------------- | --------- | ----------- | ---------------------- | ------------------------------------------------------------------------- |
| `front/00-introduction.md`             | Introduction                                          | `seeded`  | —           | Stage 0 scaffold only. | Replace in Stage 2 from outline §3.1.                                     |
| `body/01-part/00-part-introduction.md` | Part 1 introduction                                   | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/01-part/01-chapter-1.md`         | Programs, Machines, and Problems                      | `planned` | —           | —                      | Replaces the Stage 0 scaffold `body/01-part/00-chapter-1.md`.             |
| `body/01-part/02-chapter-2.md`         | Running Python: Source, Bytecode, and the Interpreter | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/01-part/03-chapter-3.md`         | Values, Names, and Types                              | `planned` | —           | —                      | Seed in Stage 2; table data record `data/ch03/`.                          |
| `body/01-part/04-chapter-4.md`         | Expressions and Statements                            | `planned` | —           | —                      | Seed in Stage 2; table data record `data/ch04/`.                          |
| `body/01-part/05-part-conclusion.md`   | Part 1 conclusion                                     | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/02-part/00-part-introduction.md` | Part 2 introduction                                   | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/02-part/01-chapter-5.md`         | Making Decisions                                      | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/02-part/02-chapter-6.md`         | Repetition with while                                 | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/02-part/03-chapter-7.md`         | Iteration with for                                    | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/02-part/04-chapter-8.md`         | Reading and Debugging Programs                        | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/02-part/05-part-conclusion.md`   | Part 2 conclusion                                     | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/03-part/00-part-introduction.md` | Part 3 introduction                                   | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/03-part/01-chapter-9.md`         | Functions as Named Computations                       | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/03-part/02-chapter-10.md`        | Parameters, Arguments, and Interfaces                 | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/03-part/03-chapter-11.md`        | Scope, Namespaces, and the Call Stack                 | `planned` | —           | —                      | Seed in Stage 2; visual `ch11-figure-01`.                                 |
| `body/03-part/04-chapter-12.md`        | Testing Functions with Evidence                       | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/03-part/05-part-conclusion.md`   | Part 3 conclusion                                     | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/04-part/00-part-introduction.md` | Part 4 introduction                                   | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/04-part/01-chapter-13.md`        | Strings and Text                                      | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/04-part/02-chapter-14.md`        | Lists and Sequences                                   | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/04-part/03-chapter-15.md`        | Tuples, Unpacking, and Records                        | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/04-part/04-chapter-16.md`        | Dictionaries and Sets                                 | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/04-part/05-chapter-17.md`        | Choosing and Combining Collections                    | `planned` | —           | —                      | Seed in Stage 2; table data record `data/ch17/`.                          |
| `body/04-part/06-part-conclusion.md`   | Part 4 conclusion                                     | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/05-part/00-part-introduction.md` | Part 5 introduction                                   | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/05-part/01-chapter-18.md`        | Modules, Packages, and the Standard Library           | `planned` | —           | —                      | Seed in Stage 2; visual `ch18-figure-01`.                                 |
| `body/05-part/02-chapter-19.md`        | Reading and Writing Files                             | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/05-part/03-chapter-20.md`        | Errors, Exceptions, and Failure                       | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/05-part/04-chapter-21.md`        | Structured Data: CSV, JSON, and Configuration         | `planned` | —           | —                      | Seed in Stage 2; table data record `data/ch21/`.                          |
| `body/05-part/05-chapter-22.md`        | Designing a Multi-File Program                        | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/05-part/06-part-conclusion.md`   | Part 5 conclusion                                     | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/06-part/00-part-introduction.md` | Part 6 introduction                                   | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/06-part/01-chapter-23.md`        | Problem Decomposition and Program Design              | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/06-part/02-chapter-24.md`        | Testing and Evidence of Correctness                   | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/06-part/03-chapter-25.md`        | References, Mutability, and Aliasing                  | `planned` | —           | —                      | Seed in Stage 2; visuals `ch25-figure-01` and `ch25-figure-02`.           |
| `body/06-part/04-chapter-26.md`        | A First Model of Cost                                 | `planned` | —           | —                      | Seed in Stage 2; visual `ch26-figure-01`; table data record `data/ch26/`. |
| `body/06-part/05-chapter-27.md`        | Reading and Refactoring a Program                     | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/06-part/06-part-conclusion.md`   | Part 6 conclusion                                     | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/07-part/00-part-introduction.md` | Part 7 introduction                                   | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/07-part/01-chapter-28.md`        | Capstone: Requirements and Design                     | `planned` | —           | —                      | Seed in Stage 2; visual `ch28-figure-01`.                                 |
| `body/07-part/02-chapter-29.md`        | Capstone: Implementation                              | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `body/07-part/03-chapter-30.md`        | Capstone: Verification, Documentation, and Handoff    | `planned` | —           | —                      | Seed in Stage 2; final chapter, no bridge.                                |
| `body/07-part/04-part-conclusion.md`   | Part 7 conclusion                                     | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `back/00-appendix-a.md`                | Python Language and Standard Library Reference        | `seeded`  | —           | Stage 0 scaffold only. | Replace in Stage 2; data record `data/app-a/`.                            |
| `back/01-appendix-b.md`                | Command-Line, Environment, and Tooling Guide          | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `back/02-appendix-c.md`                | Exercise Answers                                      | `planned` | —           | —                      | Seed in Stage 2; 300 answers.                                             |
| `back/03-glossary.md`                  | Glossary                                              | `planned` | —           | —                      | Seed in Stage 2.                                                          |
| `back/04-further-reading.md`           | Further reading                                       | `planned` | —           | —                      | Seed in Stage 2; one works-list form only.                                |

The Stage 0 scaffold `body/01-part/00-chapter-1.md` is superseded by `body/01-part/01-chapter-1.md`
and is removed in Stage 2. The scaffold is not part of the planned manifest.

The optional Preface is not present. The Introduction is `front/00-introduction.md`.

The status vocabulary is `planned`, `seeded`, `researched`, `drafted`, `checked`, `integrated`,
`released`. A substantial later change reopens the affected status.

---

## 3. Data production

| Dataset       | Owner  | Status        | Printed table      | Blockers                                                                               |
| ------------- | ------ | ------------- | ------------------ | -------------------------------------------------------------------------------------- |
| `data/ch03/`  | Ch. 3  | `not_started` | Ch. 3, Table 1     | Write the contract and verify cells against the Python type reference.                 |
| `data/ch04/`  | Ch. 4  | `not_started` | Ch. 4, Table 1     | Write the contract and verify precedence and associativity.                            |
| `data/ch17/`  | Ch. 17 | `not_started` | Ch. 17, Table 1    | Write the contract; verify the comparison against Chapter 17’s operations.             |
| `data/ch21/`  | Ch. 21 | `not_started` | Ch. 21, Table 1    | Write the contract; verify against the `csv` and `json` documentation.                 |
| `data/ch26/`  | Ch. 26 | `not_started` | Ch. 26, Table 1    | Write the contract; compute the illustrative counts and record the script.             |
| `data/app-a/` | App. A | `not_started` | App. A, Tables 1–4 | Write one contract for four tables; verify every cell against the named documentation. |

The data checker is `make check-data BOOK=book01`. A passing check will show that the record and the
printed table agree, not that every source claim is true.

---

## 4. Visual production

| Visual           | Owner      | Status    | Blockers                                                       |
| ---------------- | ---------- | --------- | -------------------------------------------------------------- |
| `ch02-figure-01` | Ch. 2, §3  | `planned` | Draw the source-to-computation pipeline; test at 3.5 in.       |
| `ch11-figure-01` | Ch. 11, §2 | `planned` | Draw the three stacked frames; verify labels.                  |
| `ch18-figure-01` | Ch. 18, §3 | `planned` | Draw the package and import graph; verify names.               |
| `ch25-figure-01` | Ch. 25, §1 | `planned` | Draw two names bound to one list; test grayscale.              |
| `ch25-figure-02` | Ch. 25, §4 | `planned` | Draw shallow versus deep copy as two stacked panels.           |
| `ch26-figure-01` | Ch. 26, §2 | `planned` | Plot illustrative growth curves; record the generating script. |
| `ch28-figure-01` | Ch. 28, §4 | `planned` | Draw the capstone architecture; verify module names.           |

The marketing cover is not an interior visual. It is recorded in
[`images/cover.md`](images/cover.md) and is excluded from this table.

---

## 5. Series position

- **Book:** 1 of 17.
- **Prerequisites:** None. This is the series entry point.
- **Hands to:** Book 02, _Discrete Mathematics_; Book 03, _Computer Organization and Architecture_;
  and Book 04, _Algorithms and Data Structures_.
- **Integration:** Cross-references name the owning book and chapter; this book defines the
  entry-level terms and does not duplicate later volumes’ definitions.

---

## 6. Open decisions and blockers

| Item                           | Decision or blocker                                                | Owner  | Next action                                                                             |
| ------------------------------ | ------------------------------------------------------------------ | ------ | --------------------------------------------------------------------------------------- |
| **Stage 2 seeding**            | 48 planned files do not exist; two scaffolds remain.               | Author | Seed every file from the outline; replace the scaffolds; remove the Chapter 1 scaffold. |
| **Python version at drafting** | Examples target 3.12+; a newer 3.x may be current at the cutoff.   | Author | Record the exact interpreter version beside every listing.                              |
| **Answer-key length**          | Appendix C is planned at 60 pages for about 300 answers plus code. | Author | Measure the drafted appendix; split by part if it exceeds the allowance.                |
| **Data verification**          | Six data records; nine display tables.                             | Author | Build contracts in Stage 5; verify every printed cell.                                  |
| **Visual production**          | Seven figures are `planned`; no asset exists.                      | Author | Produce, caption, and test in Stage 6.                                                  |
| **Capstone scope**             | The reading log is deliberately small.                             | Author | Keep the acceptance criteria in Chapter 28; defer features rather than expand.          |
| **Cover**                      | No cover asset exists.                                             | Author | Add `images/cover.jpg` before release.                                                  |
| **Rights**                     | Metadata uses the series copyright line.                           | Author | Confirm the rights basis before release.                                                |

---

## 7. Change log

| Date             | Change                                                                                                                                                        | Stage affected |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- |
| December 4, 2026 | Book directory created and configured for Stage 0.                                                                                                            | 0              |
| December 4, 2026 | Stage 1 plan written: 7 parts, 30 chapters, 3 appendices, 2 named back-matter files, 7 figures, 9 display tables, budget of 297,500 words and 605 text pages. | 1              |
