# Algorithms and Data Structures — Book Outline

**Status:** Stage 0 setup. The overview, genre choice, and series position are settled. The
structure, chapter, appendix, visual, data, and budget entries below are scaffolds to be replaced in
Stage 1.

**Authority.** This file is the book plan. [`status.md`](status.md) is the current state.
[`visuals.md`](visuals.md) is the visual register. The invariant process is
[`docs/writing-process.md`](../docs/writing-process.md).

**Contents.** [Overview](#1-book-overview) · [Scaffold structure](#2-scaffold-structure) ·
[Front matter](#3-front-matter) · [Provisional part and chapter](#4-provisional-part-and-chapter) ·
[Back matter](#5-back-matter) · [Length and budget](#6-length-and-budget) ·
[Conventions and open decisions](#7-conventions-and-open-decisions) ·
[Manifest](#8-manuscript-manifest)

---

## 1. Book overview

### 1.1 Guiding question

How do we choose and implement data structures and algorithms that meet a stated correctness and
performance requirement?

### 1.2 Provisional thesis

A data structure is a contract about cost and behavior. Complexity analysis and implementation
belong together; neither an asymptotic claim nor a passing test is enough on its own.

### 1.3 Audience

Developers who can program and have seen basic discrete mathematics; readers preparing for technical
interviews or performance-sensitive work.

### 1.4 Scope and cutoff

- **Scope:**
  - Arrays, lists, stacks, queues, hash tables, trees, heaps, and graphs.
  - Sorting, searching, selection, dynamic programming, and greedy methods.
  - Asymptotic and amortized analysis; implementation, testing, and measurement in Python.
- **Cutoff:** December 2026. Later changes in tools, specifications, law, or practice are treated as
  updates and dated in the affected unit.
- **Exclusions:** Advanced compiler optimization, distributed algorithms, and machine-learning
  models; these appear in Books 05, 16, and 12.

### 1.5 Through-lines

1. **Contract before code.** Every structure is specified by its operations, invariants, and cost
   model before it is implemented.
2. **Measure the claim.** Asymptotic analysis is paired with tests and benchmarks that state their
   inputs and environment.
3. **Practice.** Exercises include implementation, debugging, complexity analysis, and test design.
4. **Series integration.** The book supplies the algorithmic vocabulary used by Books 05, 08, 12,
   and 16.

### 1.6 Genre

**Dominant genre:** Computing — [`docs/genres/computing.md`](../docs/genres/computing.md). The Stage
1 plan will use the genre’s required modules: opening, framing, roadmap, numbered sections, feature
box, debate or its genre replacement, implications, summary, exercises, answer key, further reading,
closing note and bridge, and notes. Any omission is recorded in the outline with its reason.

### 1.7 Series position

- **Book:** 4 of 17.
- **Prerequisites:** Books 01 and 02.
- **Hands to:** Books 05, 08, 12, and 16.
- **Integration rule:** Cross-references name the book and chapter that owns a definition. This book
  does not repeat material that another volume owns; it summarizes the dependency, links to the
  owning unit, and then uses the result.

---

## 2. Scaffold structure

The Stage 0 scaffold contains one Introduction, one part, one chapter, and one appendix so that the
directory passes the structural checker and the build. Stage 1 replaces this table with the real
part, chapter, appendix, and named back-matter program.

| Unit             | File                                                           | Stage 0 role                                                 |
| ---------------- | -------------------------------------------------------------- | ------------------------------------------------------------ |
| **Introduction** | [`front/00-introduction.md`](front/00-introduction.md)         | State the book’s problem, method, scope, and reader’s route. |
| **Chapter 1**    | [`body/01-part/00-chapter-1.md`](body/01-part/00-chapter-1.md) | Provisional first chapter.                                   |
| **Appendix A**   | [`back/00-appendix-a.md`](back/00-appendix-a.md)               | Provisional reference appendix.                              |

No preface is planned. The Introduction is `front/00-introduction.md`. The real book may use one to
twelve parts and one to fifty chapters; the part count, chapter count, length band, appendix
program, and named back-matter set are Stage 1 decisions.

---

## 3. Front matter

### 3.1 Introduction

**File:** [`front/00-introduction.md`](front/00-introduction.md)

**Purpose.** State the problem, the provisional thesis, the method, the scope, the sources and
limits, the terms, and the reader’s route. Place the book in the seventeen-book series and name its
prerequisites and successors.

**Stage 0 contents.** A scaffold that states the guiding question and thesis and lists what the
Introduction must establish.

**Word target:** To be set in Stage 1.

**Visuals and data:** None at Stage 0.

### 3.2 Preface

**Not used.** The series does not require a preface. The book opens with the Introduction.

---

## 4. Provisional part and chapter

### 4.1 Part 1 — Starting Point

**Directory:** [`body/01-part/`](body/01-part/)

**Purpose.** Hold the provisional Chapter 1 while the real part structure is planned.

**Chapters:** Chapter 1.

**Part argument.** To be stated in Stage 1. The scaffold part is a structural placeholder, not a
planned grouping.

**Part introduction:** Not planned at Stage 0. Stage 1 decides whether the part needs an orientation
file.

**Part conclusion:** Not planned at Stage 0. Stage 1 decides whether the part needs a closing
synthesis.

**Hand-off:** To be defined in Stage 1.

### 4.2 Chapter 1 — Measuring Cost Before Choosing a Structure

**File:** [`body/01-part/00-chapter-1.md`](body/01-part/00-chapter-1.md)

**Guiding question:** What does it mean for an algorithm to be fast, and what must be fixed before
that question has an answer?

**Provisional claim:** Cost claims require a model, an input size, and a resource; the first design
decision is therefore to state the contract, not to pick a familiar structure.

**Coverage and exclusions:** The Stage 1 entry will bound the chapter against the rest of the book.
The scaffold covers only the question, the claim, and placeholder sections.

**Planned sections at Stage 0:**

1. **The problem and its model.** State the concrete problem, the model it assumes, and the evidence
   the chapter will use.
2. **A first worked example.** Work one complete case, including a common mistake and its
   correction.
3. **Evidence, limits, and alternatives.** State the evidence standard, the strongest countercase,
   and what the chapter cannot establish.
4. **The Debate.** State what is settled, what is open, the lesson, and the map of positions. The
   computing genre requires a real technical dispute here.

**Opening:** To be documented in Stage 3. No scene or developer anecdote is invented at Stage 0.

**Feature box:** To be selected in Stage 1 from a code walkthrough, an architecture decision, or a
measurement.

**Visuals and tables:** None registered at Stage 0. Every future visual needs a
[`visuals.md`](visuals.md) row; every display table needs an owner and a data record.

**Required modules:** The Computing genre requires the modules listed in §1.6. Stage 1 records any
omission and its reason.

**Backward connection:** The Introduction states the book’s question and route.

**Next-unit hand-off:** To be defined with the real chapter sequence in Stage 1.

**Word target:** To be set in Stage 1.

---

## 5. Back matter

### 5.1 Appendix A — Complexity and Structure Reference

**File:** [`back/00-appendix-a.md`](back/00-appendix-a.md)

**Purpose.** A reference to complexity classes, recurrence templates, operation costs for common
structures, and the book’s implementation and benchmark conventions.

**Contents at Stage 0.** A scaffold note. Stage 1 will name every promised table, document, list, or
exercise set, and will specify the data or source dependency for each item.

**Answer-key policy.** Because the series is designed for self-study, exercises are expected in
every chapter, and worked answers are planned for a separate answer-key appendix. Stage 1 records
the final location, numbering, and access.

**Data/visual dependencies:** None at Stage 0.

**Word target:** To be set in Stage 1.

At least one appendix is required. A glossary, works list, further-reading guide, or afterword is
named back matter, not an appendix. The Stage 1 plan chooses the appendix program and at most one
works-list form.

---

## 6. Length and budget

**Measure:** 500 words per text page, calibrated for a 10.5–11 pt serif on US Letter with the
project’s PDF stylesheet. Text pages are a planning allowance: each line is
`ceil(body words ÷ 500)`, and the total is the sum of the rounded lines plus the fixed
front/back-matter allowance. Notes, images, and image captions are outside the measure.

The budget is deliberately unfilled at Stage 0. In Stage 1, run
`python3 tools/estimate_book.py --markdown` with the planned part count, chapter count, appendix
types, and named back matter, paste the table here, and reconcile it with `make budget BOOK=book04`.

| Component         | Words | Text pages | Notes                                        |
| ----------------- | ----: | ---------: | -------------------------------------------- |
| Introduction      |     — |          — | Stage 1 target.                              |
| Chapter 1         |     — |          — | Stage 1 target.                              |
| Appendix A        |     — |          — | Stage 1 target.                              |
| Front/back matter |     — |         10 | Generated title, rights, and contents pages. |
| **Total**         | **—** |      **—** | Stage 0 scaffold; not a publication target.  |

No preface row is needed because no preface is planned. If the Stage 1 plan adds one, the
Introduction moves to `front/01-introduction.md` and the preface gets its own budget row.

---

## 7. Conventions and open decisions

### 7.1 Series conventions

- **Language policy.** Python 3.12+ for implementations and benchmarks; targeted PHP examples show
  the same structures in a web request where the cost matters. General examples use Python 3.12 or
  later; web examples use PHP 8.3 or later. Every listing states its version, dependencies, and
  environment.
- **Cross-references.** Refer to other books by number and title, for example “Book 04, Chapter 6.”
  A cross-reference names the unit that owns the definition; it does not duplicate the explanation.
- **No preface.** The series does not require one, and this book plans none.
- **Code and evidence.** Runnable listings are tested in the stated environment. Pseudocode is
  labeled. Benchmarks give hardware, software, workload, repetitions, and variance.
- **Typography.** Curly quotation marks and apostrophes; spaced em dashes; en dashes for ranges;
  three periods for an ellipsis.
- **Notes.** One combined named note list per manuscript unit, ordered by first reference.

### 7.2 Book-wide decisions

| Decision                     | This book                                          | Notes                                                                                    |
| ---------------------------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **Genre document**           | `docs/genres/computing.md`                         | The dominant genre. The required modules are named in §1.6.                              |
| **Index**                    | No index                                           | No back-of-book index. Search, the table of contents, and the glossary carry lookup.     |
| **Exercises and answer key** | Required for self-study                            | The default is a separate answer-key appendix; Stage 1 fixes the location and numbering. |
| **Translation policy**       | English only                                       | Translated quotations, titles, and terms are marked and sourced.                         |
| **Calendar**                 | Gregorian                                          | Dates from other systems are converted and the original is noted.                        |
| **Units**                    | SI, with explicit binary and decimal storage units | Distinguish GB from GiB and state the measurement convention.                            |
| **Research cutoff**          | December 2026                                      | Later changes are treated as updates and dated.                                          |
| **Visual program**           | To be registered in Stage 1                        | No interior visual is promised at Stage 0.                                               |
| **Cover**                    | Planned, not produced                              | The marketing cover is recorded in [`images/cover.md`](images/cover.md).                 |

---

## 8. Manuscript manifest

| File                                                           | Unit         | Stage 0 note                     |
| -------------------------------------------------------------- | ------------ | -------------------------------- |
| [`front/00-introduction.md`](front/00-introduction.md)         | Introduction | Scaffold; replace after Stage 1. |
| [`body/01-part/00-chapter-1.md`](body/01-part/00-chapter-1.md) | Chapter 1    | Scaffold; replace after Stage 1. |
| [`back/00-appendix-a.md`](back/00-appendix-a.md)               | Appendix A   | Scaffold; replace after Stage 1. |

The authoritative status record is [`status.md`](status.md). This table is a manifest only; it does
not carry file status. The Preface is not present.
