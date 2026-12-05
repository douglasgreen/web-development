# Introduction to Computer Science — Book Outline

**Status:** Stage 1 plan complete. The book is planned as seven parts, thirty chapters, three
appendices, and two named back-matter files. The manuscript files are planned but not yet seeded;
Stage 2 creates them from this outline.

**Authority.** This file is the book plan. [`status.md`](status.md) is the current state.
[`visuals.md`](visuals.md) is the visual register. The invariant process is
[`docs/writing-process.md`](../docs/writing-process.md).

**Contents.** [Overview](#1-book-overview) · [Structure](#2-structure-at-a-glance) ·
[Front matter](#3-front-matter) · [Part 1](#4-part-1--first-programs) ·
[Part 2](#5-part-2--control-flow) · [Part 3](#6-part-3--functions-and-decomposition) ·
[Part 4](#7-part-4--data-and-collections) · [Part 5](#8-part-5--structure-and-persistence) ·
[Part 6](#9-part-6--correctness-memory-and-cost) · [Part 7](#10-part-7--capstone) ·
[Appendices](#11-appendices) · [Named back matter](#12-named-back-matter) ·
[Visual register](#13-visual-register) · [Data register](#14-data-register) ·
[Budget](#15-length-and-budget) · [Conventions](#16-conventions-and-decisions) ·
[Manifest](#17-manuscript-manifest)

---

## 1. Book overview

### 1.1 Guiding question

How does a computer turn a written program into a running computation, and how can a beginner reason
about whether the result is correct?

### 1.2 Thesis

Programming is disciplined problem solving over an explicit machine model. Fluency comes from
connecting syntax, control flow, data, memory, and evidence of correctness, not from memorizing a
language. A programmer who can state a problem, choose a representation, predict a program’s
behavior, and test the result can learn another language without starting over.

### 1.3 Audience and assumed knowledge

The book is written for aspiring developers, self-taught programmers, and professionals from
adjacent fields who have no prior programming experience but are comfortable using a computer and a
terminal. It assumes arithmetic and elementary algebra, the ability to create and find files, and
the willingness to type and run code. It does not assume a mathematics background beyond that, a
particular operating system, or any previous programming language.

Accessibility is a design input. Examples do not rely on color to carry meaning; output is described
in text as well as shown; code is set as text, not as an image; and each figure has alt text that
states its subject and scope.

### 1.4 Scope, sequence, and cutoff

**In scope.** Python 3 programming from first expressions through a small multi-file program:
values, names, types, expressions, statements, decisions, loops, functions, parameters, scope, the
call stack, strings, lists, tuples, records, dictionaries, sets, modules, the standard library,
files, exceptions, CSV, JSON, configuration, testing, memory and aliasing, a first model of cost,
debugging, refactoring, and a capstone project. Problem decomposition and evidence of correctness
run through every part.

**Out of scope.** Advanced algorithms and data structures (Book 04), computer organization and
architecture (Book 03), operating systems and concurrency (Book 06), database systems (Book 08), web
application construction (Book 10), large-scale software engineering (Book 11), formal verification,
graphical user interfaces, games, and machine learning. This book uses a small machine model; it
does not teach the hardware.

**Sequence.** Seven parts. Parts 1–3 establish programs, control flow, and functions. Part 4
establishes data and collections. Part 5 adds modules, files, errors, structured data, and
multi-file design. Part 6 makes correctness, memory, and cost explicit. Part 7 is a three-chapter
capstone that integrates the book.

**Cutoff.** December 2026. The reference language is Python 3.12 or later, with CPython as the
reference implementation unless a passage names another implementation. The exact interpreter
version used for a listing is stated beside it. Later changes in Python, its documentation, or its
tooling are treated as updates and dated in the affected unit.

**Language and conventions.** English (en-US), Gregorian dates, SI units with explicit binary and
decimal storage units, curly quotation marks and apostrophes, spaced em dashes, en dashes for
ranges, and three periods for an ellipsis. Code is set in fenced blocks with a language tag.

### 1.5 Through-lines

1. **Model before rule.** Every construct is tied to an evaluation, memory, or cost model rather
   than presented as a rule to memorize.
2. **Run, test, and debug.** A program that has only been read is not evidence. Examples are
   executed, tested, and debugged in the stated environment.
3. **Representation is design.** The shape of the data determines which operations are simple, which
   are awkward, and which are wrong. Choosing a collection is a design decision, not a detail.
4. **Evidence has limits.** Tests, types, assertions, benchmarks, and proofs are different kinds of
   assurance. Each is stated with its scope.
5. **One small system, built across the book.** Exercises build from single expressions to a tested
   capstone program that reads, validates, stores, and reports on real records.
6. **Hand off cleanly.** Definitions this book owns are named once and referenced by later books;
   definitions owned by later books are summarized and handed off rather than duplicated.

### 1.6 Genre and required modules

The dominant genre is **computing**, documented in
[`docs/genres/computing.md`](../docs/genres/computing.md). Every chapter uses the genre’s required
modules, with the following book-wide choices.

| Module                      | Plan                                                                                                                                                  |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Title**                   | One level-one heading with the chapter number and a descriptive title.                                                                                |
| **Epigraphs**               | Omitted throughout. The opening supplies the concrete frame; avoiding decorative quotation keeps the evidence burden on the chapter’s own sources.    |
| **Opening**                 | 250–400 words. A documented program, bug, benchmark, or design problem. No invented developer, user, or session.                                      |
| **Framing**                 | One paragraph naming the Python version, environment, and scope.                                                                                      |
| **Roadmap**                 | One paragraph matching the actual numbered sections.                                                                                                  |
| **Numbered sections**       | Four or five teaching sections, plus a final numbered section titled **The Debate**. Subsections use `### N.M`.                                       |
| **Feature box**             | 150–250 words, led by **The code.**, **The tradeoff.**, or **The measure.**                                                                           |
| **Debate**                  | Four subsections: what is settled, what is open, the lesson, and the map of positions. A real technical or design dispute, not a language preference. |
| **Implications**            | 200–300 words on what follows for practice, safety, or the next stage of learning.                                                                    |
| **Optional threads**        | Omitted. Cross-cutting notes live in the closing note and the series bridge; no empty heading is inserted.                                            |
| **Summary**                 | Five to eight bullets, one per claim already argued. No new evidence.                                                                                 |
| **Exercises**               | Ten exercises, graded from routine to open-ended, including an implementation, a debugging, an analysis, and a test-design task.                      |
| **Answer key**              | Appendix C, numbered by chapter and exercise. Every answer is solved and tested independently before release.                                         |
| **Further reading**         | Five to eight selective, annotated, version-aware entries per chapter.                                                                                |
| **Closing note and bridge** | Every chapter except Chapter 30. The bridge names the next chapter’s opening.                                                                         |
| **Notes**                   | One combined named list at the end of each unit, ordered by first reference.                                                                          |

The omissions are deliberate: no epigraphs, no optional threads, no separate study questions, and no
back-of-book index. The exercises carry the analytical work; search, the table of contents, and the
glossary carry term lookup. The outline records these choices here so a later reviewer does not read
an omission as an oversight. The **The measure.** feature box is used only where the chapter’s
evidence is a benchmark or a measurement; it is a method close reading under the generic label, not
a replacement for the code or tradeoff box.

### 1.7 Series position

- **Book:** 1 of 17. **Prerequisites:** None. This is the series entry point.
- **Hands to:** Book 02, _Discrete Mathematics_; Book 03, _Computer Organization and Architecture_;
  and Book 04, _Algorithms and Data Structures_.
- **Definitions this book owns:** program, source code, bytecode, interpreter, value, object, name,
  binding, type, expression, statement, function, parameter, argument, return value, scope, frame,
  call stack, collection, iterable, iterator, exception, test, alias, mutability, and a first model
  of cost.
- **Definitions later books own:** formal logic, sets, graphs, proofs, and combinatorics (Book 02);
  instruction sets, caches, and memory hierarchy (Book 03); sorting, searching, trees, graphs, hash
  tables, and asymptotic analysis in depth (Book 04); type systems and language semantics (Book 05);
  processes, threads, and virtual memory (Book 06).
- **Integration rule.** A cross-reference names the book and chapter that owns a definition. This
  book summarizes the dependency, links to the owning unit, and then uses the result. It does not
  duplicate another volume’s explanation.

### 1.8 Plan at a glance

| Decision              | Plan                                                                   |
| --------------------- | ---------------------------------------------------------------------- |
| **Length band**       | Medium: 30 chapters in 7 parts.                                        |
| **Body words**        | 297,500, a planning estimate from the sizing tool.                     |
| **Text pages**        | 605 at 500 body words per text page.                                   |
| **Introduction**      | 10,000 words, 20 text pages.                                           |
| **Part framing**      | 7 introductions at 1,000 words each; 7 conclusions at 500 words each.  |
| **Chapters**          | 30 chapters at 7,500 words and 15 text pages each.                     |
| **Appendices**        | A: tables, 20 pages; B: methodology, 12 pages; C: exercises, 60 pages. |
| **Named back matter** | Glossary, 6 pages; further reading, 6 pages.                           |
| **Visuals**           | 7 original figures.                                                    |
| **Display tables**    | 9 tables supported by 6 data records.                                  |
| **Answer key**        | Appendix C, numbered by chapter and exercise.                          |
| **Preface**           | None. The Introduction is the first manuscript unit.                   |
| **Epigraphs**         | Omitted throughout; reason recorded in §1.6.                           |

---

## 2. Structure at a glance

### 2.1 Part map

|  Part | Directory                        | Title                         | Chapters | Argument                                                                                                                                                                  |
| ----: | -------------------------------- | ----------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1** | [`body/01-part/`](body/01-part/) | First Programs                | 1–4      | A program is a precise description of a computation. Before control flow, establish what a program is, how Python runs it, and how values, names, and expressions behave. |
| **2** | [`body/02-part/`](body/02-part/) | Control Flow                  | 5–8      | Decisions and repetition turn a static description into a process. State, boundaries, termination, and debugging are the core skills.                                     |
| **3** | [`body/03-part/`](body/03-part/) | Functions and Decomposition   | 9–12     | Functions name computations and define interfaces. Scope and the call stack explain how names resolve; tests turn behavior into evidence.                                 |
| **4** | [`body/04-part/`](body/04-part/) | Data and Collections          | 13–17    | The shape of the data determines which operations are simple and which are wrong. Strings, lists, tuples, records, dictionaries, and sets are design choices.             |
| **5** | [`body/05-part/`](body/05-part/) | Structure and Persistence     | 18–22    | Programs outlive one session. Modules, files, exceptions, structured data, and multi-file boundaries make persistence and failure explicit.                               |
| **6** | [`body/06-part/`](body/06-part/) | Correctness, Memory, and Cost | 23–27    | Correctness and cost are evidence-based properties. Design, testing, aliasing, measurement, and refactoring connect the program to the machine.                           |
| **7** | [`body/07-part/`](body/07-part/) | Capstone                      | 28–30    | Integrate the book in one small system: specify it, build it in tested increments, and hand it to another person.                                                         |

### 2.2 Front matter

| Unit             | File                                                   | Purpose                                                                                                                  |
| ---------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| **Introduction** | [`front/00-introduction.md`](front/00-introduction.md) | State the problem, thesis, method, scope, sources and silences, terms, and reader’s route; place the book in the series. |
| **Preface**      | —                                                      | Not used. The series does not require one, and the Introduction does the framing work.                                   |

### 2.3 Back matter

| Unit                | File                                                       | Purpose                                                                                                           |
| ------------------- | ---------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| **Appendix A**      | [`back/00-appendix-a.md`](back/00-appendix-a.md)           | Python language and standard-library reference: syntax, built-ins, collection operations, error catalog.          |
| **Appendix B**      | [`back/01-appendix-b.md`](back/01-appendix-b.md)           | Command-line, environment, and tooling guide: install, run, virtual environments, editor, tests, troubleshooting. |
| **Appendix C**      | [`back/02-appendix-c.md`](back/02-appendix-c.md)           | Worked answers to every chapter’s exercises, numbered by chapter and exercise.                                    |
| **Glossary**        | [`back/03-glossary.md`](back/03-glossary.md)               | Definitions of the terms this book owns or uses in a specialized way.                                             |
| **Further reading** | [`back/04-further-reading.md`](back/04-further-reading.md) | Tiered, annotated guide to beginner courses, Python documentation, and computing foundations.                     |

### 2.4 Reading routes

- **Full sequence.** Read the Introduction, then Parts 1–7 in order. Each chapter assumes the
  previous chapter and each part assumes the previous part.
- **Fast track for experienced programmers.** Skim Chapters 1–4, read Chapters 5–12 for
  Python-specific semantics, then read Parts 4–7. Do the capstone even if the earlier exercises are
  skipped.
- **Reference route.** Use Appendix A for syntax and error messages, Appendix B for environment
  setup, and the glossary for term lookup. Return to the chapter that owns a definition rather than
  treating the appendix as a tutorial.
- **Capstone route.** A reader who already programs in another language may start at Chapter 23,
  read Chapters 23–27 as design guidance, and use Chapters 28–30 as the project brief. The capstone
  assumes the Python constructs introduced earlier.

### 2.5 Chapter dependencies

Part 2 assumes Part 1. Part 3 assumes Parts 1–2. Part 4 assumes Parts 2–3, because collection
examples use functions and loops. Part 5 assumes Part 4. Part 6 assumes Parts 3–5. Part 7 assumes
the whole book. Within a part, each chapter assumes the previous chapter. A chapter that introduces
a forward reference names it as a preview and does not depend on the reader having read the later
unit.

### 2.6 Topic coverage

| Topic                                         | Chapters |
| --------------------------------------------- | -------- |
| Program model and execution                   | 1–2      |
| Values, names, types, expressions, statements | 3–4      |
| Decisions and iteration                       | 5–7      |
| Debugging and tracing                         | 8, 27    |
| Functions, interfaces, scope, call stack      | 9–11     |
| Unit testing and evidence                     | 12, 24   |
| Strings and collections                       | 13–17    |
| Modules and the standard library              | 18       |
| Files and structured data                     | 19, 21   |
| Errors and failure                            | 20       |
| Multi-file design and problem decomposition   | 22–23    |
| Memory, references, and aliasing              | 25       |
| Cost and performance                          | 26       |
| Refactoring and code reading                  | 27       |
| Capstone                                      | 28–30    |

---

## 3. Front matter

### 3.1 Introduction

**File:** [`front/00-introduction.md`](front/00-introduction.md)

**Purpose.** State the problem that makes the book necessary, the thesis, the method and evidence
standard, the scope and exclusions, the sources and silences, the language and terminology policy,
and the reader’s route. Place the book in the seventeen-book series and name its prerequisites and
successors.

**Contents.**

1. **The problem.** A computer executes exactly what a program says, not what its author meant. The
   gap between intention and instruction is the beginner’s central difficulty.
2. **The thesis.** Programming is disciplined problem solving over an explicit machine model;
   fluency connects syntax, control flow, data, memory, and evidence.
3. **The method and evidence.** Worked examples, runnable code, tests, memory diagrams, measured
   costs, and debates. A claim about code is supported by running it in a stated environment; a
   claim about correctness states what the evidence covers.
4. **Scope and sequence.** What the book covers, what it excludes, and why the parts are ordered as
   they are.
5. **Sources and silences.** Python’s language reference, library reference, PEPs, CPython source,
   and selected textbooks. No interviews, no ethnographic claims, no history of computing, and no
   claim that a single example represents all practice.
6. **Language, versions, and terms.** Python 3.12+, CPython as the reference implementation, en-US,
   Gregorian dates, SI units, and the terms defined at first use.
7. **The reader’s route.** The full sequence, the fast track, the reference route, and the capstone
   route.
8. **How to use the book.** Type the examples, predict before running, do the exercises, use the
   answer key after an attempt, and keep a lab notebook of failures and fixes.

**Method.** The Introduction states that the book alternates a small model with a runnable program:
state the model, run the example, test the claim, then inspect the cost or failure. It explains why
the book uses Python rather than pseudocode, and why every listing names its version and
environment.

**Sources and silences.** The Introduction names the Python documentation set, the PEP process, the
CPython repository, and the textbooks in the further-reading list. It states the limits: the book is
not a history, does not survey other languages, does not cover advanced algorithms or architecture,
and does not claim that its examples are production systems. It records that the examples are
synthetic and that no human-subjects data are used.

**Language and periodization.** The Introduction fixes Python 3.12 or later as the reference
language and CPython as the reference implementation; it explains that “Python” names the language
while “CPython” names the implementation when the distinction matters. It states the cutoff of
December 2026 and the policy for later changes.

**Reader’s route.** A short map of the seven parts and the capstone, with the dependencies in §2.5
and the alternative routes in §2.4.

**Visuals and data.** None. The Introduction uses no display table and no figure.

**Word target.** 10,000 body words, 20 text pages. Draft to about 10,300 words to offset the
calibrated output ratio.

### 3.2 Preface

**Not used.** The series does not require a preface, and the Introduction carries the framing work.
The Introduction is `front/00-introduction.md`; no file moves to `front/01-introduction.md`.

---

## 4. Part 1 — First Programs

### 4.1 Part framing

**Directory:** [`body/01-part/`](body/01-part/)

**Purpose.** Establish what a program is, how Python turns source text into a running computation,
and how values, names, types, expressions, and statements behave before control flow complicates the
picture.

**Chapters:** 1–4.

**Part argument.** A program is a precise description of a computation over a machine model. A
beginner who can distinguish source from process, value from name, and expression from statement can
predict what a small program will do before running it. That predictive habit is the foundation for
everything that follows.

**Part introduction.**
[`body/01-part/00-part-introduction.md`](body/01-part/00-part-introduction.md), 1,000 words. State
the part’s question, the run–predict–test loop, and the route through Chapters 1–4. Do not summarize
the chapters in advance.

**Part conclusion.** [`body/01-part/05-part-conclusion.md`](body/01-part/05-part-conclusion.md), 500
words. Harvest the part’s claims, give the reader a short “you can now” checklist, and bridge to
control flow. Introduce no new evidence.

**Word targets.** Part introduction 1,000 words; Part conclusion 500 words; four chapters at 7,500
words each. Part total 31,500 words.

**Hand-off.** Chapter 4 ends by showing that a program without decisions or repetition can only
describe a fixed computation; Chapter 5 introduces the first construct that lets a program choose.

### 4.2 Chapter 1 — Programs, Machines, and Problems

**File:** [`body/01-part/01-chapter-1.md`](body/01-part/01-chapter-1.md)

**Guiding question.** What is a program, what machine does it run on, and what makes a problem well
posed?

**Provisional claim.** A program is a precise description of a computation over a machine model;
learning to program means learning to state the problem, the model, and the evidence that the
program solves it.

**Coverage and exclusions.** What a program is; the distinction between source text, a running
process, and a result; the stored-program model in the small; inputs, outputs, preconditions, and
postconditions; correctness as a relation between a specification and behavior; the first complete
example. Excludes Python syntax in detail (Chapters 2–4), control flow (Part 2), and the memory
model (Chapter 25).

**Planned sections.**

1. **A program is a description, not a conversation.** Intention, instruction, syntax, and
   semantics; why a computer does exactly what the program says; the difference between a bug in the
   program and a mistake in the problem statement.
2. **The machine model.** A small stored-program model: processor, memory, input, output, and a
   program that reads a program. Enough model to explain evaluation, not a hardware chapter.
3. **Problems, specifications, and evidence.** Inputs, outputs, preconditions, postconditions,
   examples, and acceptance criteria. What it means to solve a problem, and why “it worked once” is
   weak evidence.
4. **A first complete case.** The two-line floating-point example that prints `0.30000000000000004`;
   trace the source, the literal objects, the addition, and the display conversion; separate
   language semantics from binary floating-point representation.
5. **The Debate: foundations first or projects first?** What is settled, what is open, the lesson,
   and the map of positions.

**Opening.** A two-line program that adds `0.1` and `0.2` and prints a result that is not exactly
`0.3`. The behavior is documented Python floating-point behavior, not a bug and not a mystery. End
with the guiding question: what did the machine actually do?

**Feature box.** **The code.** A 200-word walkthrough of the two-line program: the two float
objects, the addition, the binary representation that cannot represent either decimal exactly, and
the display conversion that shortens the result. State what the example does and does not prove.

**Debate.** **The Debate: foundations first or projects first?** _Settled:_ a learner needs both a
model and a motivating program, and neither substitutes for the other. _Open:_ how much machine
model should precede the first project, and when a project should be allowed to outrun the model.
_The lesson:_ this book interleaves a small model with runnable programs so that neither becomes an
abstraction with no evidence. _The map of positions:_ foundations-first curricula, projects-first
curricula, and tool-first introductions, with the trade-offs each accepts.

**Implications.** Precise problem statements and explicit evidence are not academic formalities;
they are how a beginner avoids debugging the wrong problem. The chapter sets up the book’s habit of
predicting before running and testing before claiming.

**Summary and exercises.** Five summary bullets: program as description; source versus process; the
small machine model; specification and evidence; the floating-point case. Ten exercises: run and
predict the opening program; write a specification for a daily task; identify ambiguity in a
request; distinguish a program bug from a specification bug; test a claim about integer arithmetic;
and design one test for a small function described in prose.

**Further reading.** Python’s floating-point tutorial and language reference; the Python Tutorial’s
first chapters; a short history of the stored-program model; a textbook chapter on specifications;
one accessible essay on computational thinking, with a note on its limits.

**Visuals and tables.** None. The chapter uses the two-line program and its output as the concrete
exhibit.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** The Introduction asks how a written program becomes a running computation;
this chapter gives the first, small answer.

**Next-unit hand-off.** Chapter 2 runs the program for real and asks what “running Python” means at
the command line, in the REPL, and in memory.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words to offset the
calibrated 0.971 output ratio.

### 4.3 Chapter 2 — Running Python: Source, Bytecode, and the Interpreter

**File:** [`body/01-part/02-chapter-2.md`](body/01-part/02-chapter-2.md)

**Guiding question.** What actually happens when you type `python hello.py` and press Enter?

**Provisional claim.** Running Python is a pipeline of parsing, compilation to bytecode, and
evaluation by an interpreter; the REPL and script paths differ in what persists, what is compiled,
and what the programmer can inspect.

**Coverage and exclusions.** Checking the interpreter version; the REPL, a script, and `python -c`;
arguments and exit status; source encoding; parsing; bytecode and `__pycache__`; a first look at
`dis`; reading a traceback from the bottom up; syntax errors versus runtime errors. Excludes virtual
environments and package installation (Chapter 18 and Appendix B), packaging and distribution, and
other Python implementations beyond a note.

**Planned sections.**

1. **The command line is part of the environment.** `python3`, version checks, arguments, working
   directory, exit status, and the difference between “the program failed” and “the command failed.”
2. **Two ways to run: the REPL and a script.** What persists between inputs, what is compiled
   together, when to experiment interactively, and when to write a file.
3. **Source, parse tree, bytecode, and evaluation.** The pipeline; why `__pycache__` appears; what
   `dis` shows; what the bytecode does not tell you about the source.
4. **When it goes wrong: the first traceback.** Read from the bottom up; distinguish a syntax error
   from an exception; locate the frame; quote the exact message and version.
5. **The Debate: is Python interpreted or compiled?** What is settled, what is open, the lesson, and
   the map of positions.

**Opening.** The same expression entered in the REPL and placed in a file, with different
persistence and output. The reader sees that “running Python” is not one action. The example is
reproducible in CPython 3.12+.

**Feature box.** **The measure.** Time a tiny script’s startup, inspect its bytecode with `dis`, and
separate interpreter startup, compilation, and execution. State the hardware, Python version,
repetitions, and what the measurement does not establish.

**Debate.** **The Debate: is Python interpreted or compiled?** _Settled:_ CPython parses and
compiles source to bytecode, then evaluates that bytecode; “interpreted” and “compiled” name
strategies, not a single essence. _Open:_ where the boundary matters for startup, distribution, and
optimization, especially with just-in-time compilers and alternate implementations. _The lesson:_
describe the implementation and version rather than arguing about the label. _The map of positions:_
pure-interpreter descriptions, bytecode-compiler descriptions, JIT-first descriptions, and the
language-versus-implementation distinction.

**Implications.** A beginner who knows the pipeline can read a traceback, find the file that
actually ran, and avoid debugging a stale or wrong program. The chapter also establishes the
discipline of naming the interpreter version in every claim.

**Summary and exercises.** Five bullets: the command line as environment; REPL versus script; the
compile-and-evaluate pipeline; traceback reading; version-sensitive claims. Ten exercises: print
`sys.version`; run a script from another directory; compare REPL and file behavior; induce and read
a syntax error; induce and read a runtime error; inspect bytecode; explain `__pycache__`; and write
a minimal reproduction for a failing command.

**Further reading.** The Python command-line documentation; the language reference’s execution
model; the `dis` module documentation; the CPython developer guide’s compiler overview; one short
essay on bytecode and virtual machines.

**Visuals and tables.** `ch02-figure-01` (Figure 1), the source-to-computation pipeline. No display
table.

**Modules.** Standard computing set; feature box is **The measure.**; debate as above; no omissions.

**Backward connection.** Chapter 1 described a program as a computation over a machine model; this
chapter shows the first stage of that model in a real interpreter.

**Next-unit hand-off.** Chapter 3 asks what the interpreter is manipulating: values, their types,
and the names that refer to them.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 4.4 Chapter 3 — Values, Names, and Types

**File:** [`body/01-part/03-chapter-3.md`](body/01-part/03-chapter-3.md)

**Guiding question.** What is a value, what is a name, and why does the type of a value matter?

**Provisional claim.** Python values are objects with types that determine which operations are
valid; names are bindings to objects, and assignment binds a name rather than copying a value.

**Coverage and exclusions.** Literals; integers, floats, booleans, strings, and `None`; `type`,
`isinstance`, and conversion; assignment and rebinding; naming rules; the first distinction between
identity and equality; dynamic typing. Excludes collections (Part 4), mutability and aliasing in
depth (Chapter 25), and numeric representation at the hardware level (Book 03).

**Planned sections.**

1. **Values and their types.** Objects, types, and operations; why `1 + "1"` fails while `"1" + "1"`
   succeeds; reading a `TypeError`.
2. **Names and assignment.** Binding, rebinding, `=` versus `==`; names have no type, objects do; a
   first name-and-object diagram.
3. **Numbers and text.** Integers and floats; division and rounding; precision; string literals and
   conversion; when conversion raises.
4. **Booleans, `None`, and truthiness.** Comparisons, `bool`, `None` as absence, and the difference
   between false and missing.
5. **The Debate: static or dynamic typing?** What is settled, what is open, the lesson, and the map
   of positions.

**Opening.** `1 + "1"` raises a `TypeError`, while `"1" + "1"` produces `"11"`; the type of the
value, not the appearance of the character, decides. The example is documented and reproducible.

**Feature box.** **The code.** Trace three assignments and one rebinding, showing the name, the
object, its type, and its identity. Distinguish rebinding from mutation, and preview why the
distinction matters in Chapter 25 without depending on it.

**Debate.** **The Debate: static or dynamic typing?** _Settled:_ static checking catches some errors
before execution and dynamic checking catches others at runtime; both are evidence with costs.
_Open:_ which mix is better for beginners, large teams, rapid prototypes, and long-lived systems.
_The lesson:_ type checking is a design choice about when and where errors are caught, not a test of
language quality. _The map of positions:_ static-first, dynamic-first, gradual typing, and
runtime-contract approaches, compared on error timing, annotation cost, tooling, and change
tolerance.

**Implications.** A type error is information about the program’s model, not an insult from the
interpreter. Reading the type and the operation together is the first diagnostic skill.

**Summary and exercises.** Five bullets: values and types; names and binding; numbers and precision;
`None` and truthiness; dynamic typing as a design choice. Ten exercises: predict the type of
expressions; convert safely; explain `1 + "1"`; distinguish `None` from `0` and `""`; rebind without
mutating; write a type table for six values; and test a conversion boundary.

**Further reading.** Python’s built-in types reference; the language reference on names and binding;
the floating-point tutorial; a short introduction to type systems; PEP 484 as the starting point for
optional type hints, with a note that this book introduces hints only as documentation.

**Visuals and tables.** Ch. 3, Table 1, “Python’s core scalar types,” supported by `data/ch03/`. The
table lists type, example literals, typical operations, and one notable limit per type.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapter 2 showed the interpreter evaluating source; this chapter names the
things it evaluates.

**Next-unit hand-off.** Chapter 4 combines values into expressions and uses statements to change the
program’s state.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 4.5 Chapter 4 — Expressions and Statements

**File:** [`body/01-part/04-chapter-4.md`](body/01-part/04-chapter-4.md)

**Guiding question.** How does Python evaluate an expression, and when does a statement change the
program’s state?

**Provisional claim.** Expressions produce values by a defined evaluation order; statements perform
actions, and the distinction explains precedence, side effects, and readable code.

**Coverage and exclusions.** Operators, precedence, associativity, short-circuit evaluation,
function calls, assignment, augmented assignment, `print`, `input`, comments, and line structure.
Excludes control flow (Part 2), function definition (Part 3), and full style-guide enforcement.

**Planned sections.**

1. **Expressions have a value.** Literals, names, calls, and operators; evaluation order;
   parentheses as grouping rather than decoration.
2. **Precedence and associativity.** The precedence table; exponentiation’s right associativity;
   comparison chaining; the `not`/`and`/`or` order; common surprises.
3. **Statements do something.** Assignment, expression statements, `print`, `input`, and side
   effects; the difference between a value and an effect.
4. **Reading and writing a line of code.** Names, spacing, comments, line length, and a short review
   checklist; when to name an intermediate value.
5. **The Debate: expressions or statements?** What is settled, what is open, the lesson, and the map
   of positions.

**Opening.** `2 ** 3 ** 2` evaluates to `512`, not `64`; the surprise is a precedence and
associativity fact, not a quirk. The example is documented and can be checked in the REPL.

**Feature box.** **The tradeoff.** Rewrite a dense expression as a sequence of named intermediate
values. Compare the one-line version, the named version, and a version with a comment; state which
is easier to debug and why.

**Debate.** **The Debate: expression-oriented or statement-oriented code?** _Settled:_ Python has
both expressions and statements, and both are necessary. _Open:_ how far to push chained
expressions, comprehensions, and one-line assignments before readability and traceability suffer.
_The lesson:_ choose the form that makes the evaluation order and the intermediate values visible to
the next reader. _The map of positions:_ expression-oriented style, explicit-statement style, and
style guides that set local rules, compared on debugging, naming, and change cost.

**Implications.** Most beginner “operator bugs” are evaluation-order bugs. A programmer who can
point to the subexpression that produced a value can debug it.

**Summary and exercises.** Five bullets: expression versus statement; evaluation order; precedence
and associativity; side effects; naming intermediate values. Ten exercises: evaluate expressions;
add parentheses to change meaning; explain short-circuiting; rewrite a statement as an expression
where possible; identify side effects; format a receipt; and design a readability review for a
peer’s line of code.

**Further reading.** Python’s expressions and operator-precedence reference; the language reference
on simple statements; PEP 8’s readability guidance; one chapter on expression evaluation from a
programming-languages text; a short note on the difference between syntax and semantics.

**Visuals and tables.** Ch. 4, Table 1, “Operator precedence and associativity,” supported by
`data/ch04/`. The table is ordered by precedence and gives an example for each row.

**Modules.** Standard computing set; feature box is **The tradeoff.**; debate as above; no
omissions.

**Backward connection.** Chapter 3 defined values and names; this chapter defines the expressions
that combine them and the statements that act on them.

**Next-unit hand-off.** A program made only of expressions and assignments can describe one fixed
computation. Chapter 5 adds the first construct that lets it choose.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 4.6 Part 1 conclusion

**File:** [`body/01-part/05-part-conclusion.md`](body/01-part/05-part-conclusion.md)

**Purpose.** Harvest the part’s claims and give the reader a concrete “you can now” list: explain
what a program is, run a script and the REPL, read a first traceback, distinguish values from names,
predict the type of an expression, and use precedence correctly. Bridge to control flow by showing
the limits of a fixed computation.

**Contents.** Three short movements: what the part established; the habits it installed (predict,
run, read the error, reduce the case); and the question the next part answers. No new evidence and
no chapter summary in advance.

**Word target.** 500 body words, 1 text page.

---

## 5. Part 2 — Control Flow

### 5.1 Part framing

**Directory:** [`body/02-part/`](body/02-part/)

**Purpose.** Turn a static description into a process. Decisions and repetition are where programs
acquire state, boundaries, and termination conditions, and where debugging becomes a daily skill.

**Chapters:** 5–8.

**Part argument.** Control flow is the first place where a program’s behavior depends on its input
and its own prior state. A conditional must be exhaustive and correctly ordered; a loop must make
progress and terminate. Both are easier to reason about with a trace than with intuition, and both
fail at boundaries.

**Part introduction.**
[`body/02-part/00-part-introduction.md`](body/02-part/00-part-introduction.md), 1,000 words. State
the part’s question, the trace-table habit, and the route through Chapters 5–8. Do not preview every
chapter.

**Part conclusion.** [`body/02-part/05-part-conclusion.md`](body/02-part/05-part-conclusion.md), 500
words. Harvest the part’s claims, give a “you can now” checklist for decisions, loops, and
debugging, and bridge to functions. Introduce no new evidence.

**Word targets.** Part introduction 1,000 words; Part conclusion 500 words; four chapters at 7,500
words each. Part total 31,500 words.

**Hand-off.** Chapter 8 ends with a debugged program that still duplicates the same logic in three
places; Chapter 9 turns that duplication into the motivating case for functions.

### 5.2 Chapter 5 — Making Decisions

**File:** [`body/02-part/01-chapter-5.md`](body/02-part/01-chapter-5.md)

**Guiding question.** How does a program choose among alternatives without ambiguity?

**Provisional claim.** A conditional is a guard over a boolean expression; correctness depends on
exhaustive, ordered conditions and explicit boundaries.

**Coverage and exclusions.** Comparisons, boolean operators, truthiness, `if`/`elif`/`else`, nested
conditionals, guard clauses, boundary testing, and a brief look at `match`/`case`. Excludes loops
(Chapters 6–7) and pattern matching in depth (Book 05).

**Planned sections.**

1. **Booleans and comparisons.** `==`, `is`, ordering, chained comparisons, and floating-point
   comparison; when equality is the wrong question.
2. **`if`/`elif`/`else` as a decision table.** Conditions are tested in order; the first true branch
   wins; overlapping and unreachable branches.
3. **Boundaries and exhaustive cases.** The leap-year rule; intervals; off-by-one errors; how to
   choose the edge cases to test.
4. **Guard clauses and early exit.** Flattening nested conditionals; keeping the main path visible;
   cleanup before return.
5. **The Debate: single exit or early return?** What is settled, what is open, the lesson, and the
   map of positions.

**Opening.** A leap-year function that returns the wrong answer for 1900 and 2000 because the
century rule is incomplete. The Gregorian rule is documented; the failure is a boundary and ordering
error, not a mystery.

**Feature box.** **The code.** Build the leap-year condition step by step, then test 1900, 2000,
2023, and 2024. Show the failed version, the corrected condition, and the test that would have
caught it.

**Debate.** **The Debate: single exit or early return?** _Settled:_ both forms can express the same
decision, and either can be clear or tangled. _Open:_ which form makes failure paths and cleanup
easier to review in a long function. _The lesson:_ match the control structure to the number and
kind of failure paths, and keep the main path visible. _The map of positions:_
single-entry/single-exit structured programming, guard-clause style, and pattern-matching style,
compared on nesting, cleanup, and reviewability.

**Implications.** Boundary errors are not rare edge cases; they are the normal failure mode of
decisions. A programmer who writes the boundary cases before the condition writes fewer wrong
programs.

**Summary and exercises.** Five bullets: boolean expressions; ordered branches; boundary cases;
guard clauses; decision structure as design. Ten exercises: complete a truth table; repair an
overlapping condition; write leap-year tests; rewrite nested conditionals as guards; classify a
triangle with invalid inputs; and design a decision table for a shipping rule.

**Further reading.** Python’s boolean operations reference; the `if` statement reference; a short
chapter on boundary-value testing; a design essay on guard clauses; one historical note on
structured programming, with a caution about applying it literally.

**Visuals and tables.** None. The decision table is presented as prose and a code listing, not a
display table.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapter 4 showed that expressions produce values; this chapter uses boolean
values to choose a statement.

**Next-unit hand-off.** A decision runs once. Chapter 6 asks how to repeat a decision until a
condition changes.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 5.3 Chapter 6 — Repetition with while

**File:** [`body/02-part/02-chapter-6.md`](body/02-part/02-chapter-6.md)

**Guiding question.** How can a program repeat work without losing track of its state?

**Provisional claim.** A `while` loop is a state machine; it terminates only when its condition
becomes false, and a loop invariant explains why each iteration makes progress.

**Coverage and exclusions.** `while`, sentinel loops, input validation, `break` and `continue`, loop
`else`, infinite loops, accumulators, trace tables, termination arguments, and the Collatz
conjecture as an open termination case. Excludes `for` loops (Chapter 7) and asymptotic cost
(Chapter 26).

**Planned sections.**

1. **State before, during, and after a loop.** Initialization, condition, body, update; a trace
   table with one row per iteration.
2. **Sentinel and validation loops.** Reading until a sentinel; validating input without duplicating
   the prompt; the loop-and-a-half pattern.
3. **`break`, `continue`, and loop `else`.** Control transfer, readability, and the traps each
   creates.
4. **Termination and invariants.** Variant and invariant; why “it usually stops” is not an argument;
   Collatz as a case where termination is open.
5. **The Debate: must every loop have a termination proof?** What is settled, what is open, the
   lesson, and the map of positions.

**Opening.** A countdown loop that prints one extra value because the update occurs after the print,
then a version that never stops because the update is missing. Both are reproducible and easy to
trace.

**Feature box.** **The measure.** Instrument a loop with a counter and a trace table, run it on
three inputs, and show how the iteration count changes. State what the trace establishes and what it
does not.

**Debate.** **The Debate: must every loop have a termination proof?** _Settled:_ a loop that does
not make progress may run forever, and a stated variant is the strongest evidence of termination.
_Open:_ how much formality a beginner should use, and when a defensive bound or a test is the
proportionate response. _The lesson:_ make the progress argument explicit in the code and the
review, even when the proof is informal. _The map of positions:_ formal invariant-and-variant
proofs, test-and-bound practice, and language-level termination checkers, compared on assurance and
cost.

**Implications.** Most infinite loops are state-update bugs, not condition bugs. A trace table finds
them faster than another print statement.

**Summary and exercises.** Five bullets: loop state; sentinel and validation patterns; control
transfer; termination and invariants; the limits of testing termination. Ten exercises: trace a loop
by hand; repair an off-by-one; rewrite a duplicated prompt; add a bound; find a missing update;
prove termination for a simple countdown; and test a loop with zero, one, and many iterations.

**Further reading.** Python’s `while` statement reference; a chapter on loop invariants from a
discrete-mathematics text; a short note on the Collatz conjecture; a style guide’s advice on `break`
and `continue`; one empirical study of loop defects, with its limits.

**Visuals and tables.** None. Trace tables appear as small code-adjacent tables in the chapter; they
are not display tables and carry no data record.

**Modules.** Standard computing set; feature box is **The measure.**; debate as above; no omissions.

**Backward connection.** Chapter 5 chose one branch; this chapter repeats a branch while a condition
holds.

**Next-unit hand-off.** A `while` loop can iterate over anything if the programmer maintains the
index. Chapter 7 introduces the iterator protocol, which removes most of that bookkeeping.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 5.4 Chapter 7 — Iteration with for

**File:** [`body/02-part/03-chapter-7.md`](body/02-part/03-chapter-7.md)

**Guiding question.** How does Python iterate over a collection, and when is a `for` loop clearer
than a `while` loop?

**Provisional claim.** A `for` loop consumes an iterable and binds each item in turn; choosing the
right iterable removes index bookkeeping and many boundary errors.

**Coverage and exclusions.** The iteration protocol; `iter` and `next`; `range`; `enumerate`, `zip`,
`reversed`, and `sorted`; nested loops; accumulator patterns; an introduction to comprehensions;
choosing between `for` and `while`. Excludes generator functions and advanced `itertools` (Book 05)
and algorithm analysis (Book 04).

**Planned sections.**

1. **The iteration protocol.** What `for` actually does; iterables versus iterators; exhaustion; why
   an iterator can be consumed only once.
2. **`range` and index-free loops.** Start, stop, and step; the exclusive stop; when an index is
   still needed; `enumerate` as the safe alternative.
3. **Accumulation patterns.** Sum, count, filter, transform, find, and build; one pattern per
   example; the initialization and update that each requires.
4. **Nested loops and comprehensions.** Cartesian products; loop order; when a comprehension is
   clearer and when it hides the state.
5. **The Debate: index loops or iterators?** What is settled, what is open, the lesson, and the map
   of positions.

**Opening.** `range(1, 10)` prints 1 through 9, so a total that was supposed to include the tenth
reading misses it. The exclusive stop is documented; the bug is a boundary assumption.

**Feature box.** **The code.** Rewrite an index-based summation as an iterator loop and then as a
comprehension. Compare readability, failure modes, and what each version makes explicit.

**Debate.** **The Debate: index loops or iterators?** _Settled:_ Python’s `for` consumes an
iterable, and index loops are a special case that requires manual bounds management. _Open:_ when an
explicit index is clearer, and how far comprehensions should replace loops. _The lesson:_ choose the
abstraction that matches the data and keeps the boundary visible. _The map of positions:_
iterator-first style, index-first style, and comprehension-heavy style, compared on clarity, error
rate, and debuggability.

**Implications.** Most “loop” bugs are really boundary or state bugs. Removing the index removes one
source of both.

**Summary and exercises.** Five bullets: the iteration protocol; `range`; accumulation patterns;
nested loops; comprehension trade-offs. Ten exercises: trace `range`; convert a `while` loop to
`for`; sum with a condition; use `enumerate` and `zip`; flatten a nested loop; rewrite a
comprehension as a loop; and design tests for an empty iterable.

**Further reading.** Python’s iterator and `for` reference; the `itertools` documentation as a
preview; a chapter on sequence processing from a programming text; a style guide’s comprehension
guidance; one short essay on abstraction and loops.

**Visuals and tables.** None. The loop-pattern comparison is prose and code, not a display table.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapter 6 maintained the loop state by hand; this chapter delegates
iteration to the object being traversed.

**Next-unit hand-off.** Even a well-chosen loop can be wrong. Chapter 8 makes debugging a
deliberate, evidence-gathering process.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 5.5 Chapter 8 — Reading and Debugging Programs

**File:** [`body/02-part/04-chapter-8.md`](body/02-part/04-chapter-8.md)

**Guiding question.** When a program misbehaves, how do you find the cause without guessing?

**Provisional claim.** Debugging is a controlled experiment: reproduce, observe, hypothesize,
predict, test, and reduce; tools only speed up that loop.

**Coverage and exclusions.** Reading tracebacks; print and assertion tracing; an interactive
debugger; minimal reproducible examples; bisection; common bug classes (off-by-one, wrong variable,
mutation during iteration, truthiness, stale state); asking a good question. Excludes systematic
testing (Chapters 12 and 24) and performance profiling (Chapter 26).

**Planned sections.**

1. **Reproduce before you repair.** Minimal input, determinism, environment, version, and a written
   observation; the difference between a symptom and a cause.
2. **Read the traceback.** Bottom-up reading; frames; exception type; the last line is not always
   the cause; syntax errors versus exceptions.
3. **Observe with print, assertions, and a debugger.** What each tool reveals; breakpoints; watch
   expressions; assertions as executable assumptions.
4. **Hypothesize and reduce.** Binary-search the program; change one thing at a time; keep a
   debugging log; reduce to a minimal example.
5. **The Debate: print debugging or a debugger?** What is settled, what is open, the lesson, and the
   map of positions.

**Opening.** A short program with three bugs produces a traceback and a wrong result. The first task
is to find the first wrong value, not the last symptom. The example is constructed for the book and
fully reproducible.

**Feature box.** **The code.** Walk a failing function through a print trace and a debugger session;
record the hypothesis, the prediction, and the observation at each step. Show where intuition was
wrong.

**Debate.** **The Debate: print debugging or a debugger?** _Settled:_ both are observation tools,
and both beat guessing. _Open:_ which is faster for a given bug, environment, and experience level.
_The lesson:_ choose the tool that makes the smallest useful observation with the least disturbance.
_The map of positions:_ print-first debugging, debugger-first debugging, and formal/trace-based
methods, compared on setup cost, reproducibility, and insight.

**Implications.** Debugging is not a sign that the programmer failed; it is the normal way a
program’s model is corrected. A written debugging log turns a frustrating session into reusable
evidence.

**Summary and exercises.** Five bullets: reproduction; traceback reading; observation tools;
hypothesis and reduction; the limits of intuition. Ten exercises: read five tracebacks; reduce a
failing program; find an off-by-one; use `assert` to test an assumption; debug a
mutation-during-iteration bug; write a minimal reproduction; and review a peer’s debugging log.

**Further reading.** Python’s `traceback` and `pdb` documentation; a chapter on scientific
debugging; a short guide to minimal reproducible examples; one essay on the psychology of debugging,
with its limits; a vendor debugging guide, version-checked.

**Visuals and tables.** None. The debugging loop is described in prose; a cycle diagram would
decorate rather than argue.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapters 5–7 built decisions and loops; this chapter supplies the method
for finding where they went wrong.

**Next-unit hand-off.** The debugged program still repeats the same calculation in three places.
Chapter 9 turns that duplication into a function.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 5.6 Part 2 conclusion

**File:** [`body/02-part/05-part-conclusion.md`](body/02-part/05-part-conclusion.md)

**Purpose.** Harvest the part’s claims and give the reader a “you can now” list: write and order
conditionals, choose between `while` and `for`, trace a loop, state a termination argument, and
debug with a controlled experiment. Bridge to functions by naming the duplication that remains.

**Contents.** Three movements: control flow as state; boundaries and termination; debugging as
evidence. End with the duplication problem that Chapter 9 solves. No new evidence.

**Word target.** 500 body words, 1 text page.

---

## 6. Part 3 — Functions and Decomposition

### 6.1 Part framing

**Directory:** [`body/03-part/`](body/03-part/)

**Purpose.** Teach functions as named computations with interfaces, explain how names resolve
through scope and the call stack, and turn behavior into evidence with tests.

**Chapters:** 9–12.

**Part argument.** Functions are the first tool for managing complexity. A function names a
computation, fixes its inputs and output, and hides its implementation. Parameters are the
interface, scope explains which names are visible, and tests make the function’s behavior
inspectable.

**Part introduction.**
[`body/03-part/00-part-introduction.md`](body/03-part/00-part-introduction.md), 1,000 words. State
the part’s question, the contract metaphor, and the route through Chapters 9–12. Do not summarize
every chapter.

**Part conclusion.** [`body/03-part/05-part-conclusion.md`](body/03-part/05-part-conclusion.md), 500
words. Harvest the part’s claims, give a “you can now” checklist for functions, interfaces, scope,
and tests, and bridge to data. No new evidence.

**Word targets.** Part introduction 1,000 words; Part conclusion 500 words; four chapters at 7,500
words each. Part total 31,500 words.

**Hand-off.** Chapter 12 ends with a tested function that manipulates a string; Chapter 13 asks what
a string actually is and why its representation matters.

### 6.2 Chapter 9 — Functions as Named Computations

**File:** [`body/03-part/01-chapter-9.md`](body/03-part/01-chapter-9.md)

**Guiding question.** What does a function package, and what makes a good one?

**Provisional claim.** A function names a computation, fixes its inputs and output, and hides its
implementation; a good function has one job and a testable contract.

**Coverage and exclusions.** `def`, calls, `return`, parameters, docstrings, pure functions and side
effects, one-job design, and a first `main()` pattern. Excludes parameter binding details (Chapter
10), scope and recursion (Chapter 11), and testing (Chapter 12).

**Planned sections.**

1. **From repeated code to a function.** Duplication, naming, parameters, and return; the refactor
   that removes three copies of one calculation.
2. **The call contract.** Inputs, output, preconditions, postconditions, and a docstring that states
   them; what the caller may assume.
3. **Pure functions and side effects.** Same input, same output; I/O at the edges; why a function
   that prints is harder to test.
4. **Designing small functions.** One job, a descriptive name, early return, and no boolean flags
   that switch behavior; a before-and-after refactor.
5. **The Debate: pure functions or procedures?** What is settled, what is open, the lesson, and the
   map of positions.

**Opening.** The same sales-tax calculation appears in three places with three different rounding
rules. The program works until one copy changes. The example is constructed for the book and fully
reproducible.

**Feature box.** **The code.** Extract the calculation into one function with a docstring and three
tests. Show the call sites before and after, and state what the refactor did not fix.

**Debate.** **The Debate: pure functions or procedures?** _Settled:_ Python functions can compute a
value, perform an effect, or both, and each form has costs. _Open:_ how much of a program should be
pure, and where I/O belongs. _The lesson:_ separate computation from I/O so the computation can be
tested and reused. _The map of positions:_ functional purity, pragmatic procedure style, and
object-oriented encapsulation, compared on testability, reuse, and ceremony.

**Implications.** A function is the smallest unit of reuse and the smallest unit of test. Naming a
computation is also a way to think about it.

**Summary and exercises.** Five bullets: functions as named computations; the call contract; pure
versus impure; one-job design; `main()`. Ten exercises: extract a repeated calculation; write a
docstring with pre/postconditions; convert a printing function to a returning one; split a multi-job
function; design a function signature from a sentence; and test a pure function at three points.

**Further reading.** Python’s function-definition reference; a chapter on procedural decomposition;
a short essay on pure functions; PEP 257 on docstrings; one design chapter on naming and cohesion.

**Visuals and tables.** None. The call contract is shown in a code listing and a docstring, not a
display table.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapter 8 ended with duplicated logic; this chapter gives it a name and a
boundary.

**Next-unit hand-off.** A function is only as good as its interface. Chapter 10 examines how
arguments bind to parameters and how defaults can betray a caller.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 6.3 Chapter 10 — Parameters, Arguments, and Interfaces

**File:** [`body/03-part/02-chapter-10.md`](body/03-part/02-chapter-10.md)

**Guiding question.** How should a function accept input so that callers cannot misuse it?

**Provisional claim.** A function’s parameters are its interface; explicit, well-named parameters
and safe defaults prevent more bugs than flexible argument lists.

**Coverage and exclusions.** Positional and keyword arguments, defaults, the mutable-default trap,
`*args` and `**kwargs`, keyword-only parameters, validation, and an introduction to type hints as
documentation. Excludes scope and the call stack (Chapter 11), classes and protocols (Book 05), and
full API design (Book 11).

**Planned sections.**

1. **Binding arguments to parameters.** Positional, keyword, and default binding; evaluation order;
   the difference between an argument and a parameter.
2. **The mutable-default trap.** Why `def add(item, bucket=[])` accumulates across calls; the `None`
   sentinel fix; how to test it.
3. **Flexible signatures and their cost.** `*args`, `**kwargs`, keyword-only parameters, and
   forwarding; when flexibility improves an interface and when it hides one.
4. **Designing an interface.** Names, order, defaults, validation, and type hints; a short
   interface-review checklist.
5. **The Debate: explicit signatures or flexible APIs?** What is settled, what is open, the lesson,
   and the map of positions.

**Opening.** A function with a list default returns the previous caller’s data on the second call.
The behavior is documented Python semantics, and the failure is easy to reproduce.

**Feature box.** **The tradeoff.** Compare a flexible `*args, **kwargs` wrapper with an explicit
signature on discoverability, error messages, and change safety. Show the caller’s view of each.

**Debate.** **The Debate: explicit signatures or flexible APIs?** _Settled:_ an explicit signature
documents the contract and produces better errors; flexibility buys forwarding and extension at the
cost of discoverability. _Open:_ when a library genuinely needs a flexible surface, and how to
document it. _The lesson:_ default to the narrowest signature that does the job; widen it only with
evidence. _The map of positions:_ minimal-interface design, flexible-API design, and typed-protocol
design, compared on learnability, compatibility, and error quality.

**Implications.** Most “impossible” Python bugs at this level are interface bugs: a caller passed
the wrong thing, or a default was shared. A clear interface prevents both.

**Summary and exercises.** Five bullets: argument binding; defaults; mutable defaults; flexible
signatures; interface review. Ten exercises: predict binding; repair a mutable default; add
keyword-only validation; write a wrapper with `*args`; compare two signatures; add type hints to a
function; and design a test for a bad argument.

**Further reading.** Python’s argument-binding reference; the language reference on default
parameters; PEP 3102 on keyword-only arguments; PEP 484 on type hints; a chapter on API design from
a software-engineering text.

**Visuals and tables.** None. Binding rules are shown through calls and a trace, not a display
table.

**Modules.** Standard computing set; feature box is **The tradeoff.**; debate as above; no
omissions.

**Backward connection.** Chapter 9 defined a function’s contract in prose; this chapter makes the
parameter list enforce it.

**Next-unit hand-off.** Parameters bind names inside a function. Chapter 11 explains where those
names live and how the call stack keeps them separate.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 6.4 Chapter 11 — Scope, Namespaces, and the Call Stack

**File:** [`body/03-part/03-chapter-11.md`](body/03-part/03-chapter-11.md)

**Guiding question.** When two functions use the same name, which value does the program see?

**Provisional claim.** Python resolves names by lexical scope and keeps each call’s locals in a
stack frame; understanding frames explains scope errors, tracebacks, and recursion.

**Coverage and exclusions.** Namespaces, the LEGB rule, local and global names, `global` and
`nonlocal`, frames, the call stack, recursion as a stack, recursion depth, and closures as a
preview. Excludes the object memory model (Chapter 25) and recursion algorithms (Book 04).

**Planned sections.**

1. **Namespaces and the LEGB rule.** Local, enclosing, global, and built-in lookup; why a name can
   resolve differently inside and outside a function.
2. **Frames and the call stack.** Each call’s arguments and locals; traceback frames; the active
   frame; recursion depth and `sys.getrecursionlimit()`.
3. **`global` and `nonlocal`.** Rebinding versus mutating; why global state makes a program harder
   to test; when a closure is the better tool.
4. **Recursion as a stack.** Base case, recursive case, and the call stack; a factorial and a
   nested-structure example; when recursion is and is not appropriate.
5. **The Debate: lexical or dynamic scope?** What is settled, what is open, the lesson, and the map
   of positions.

**Opening.** A function reads a name and then assigns to it, producing an `UnboundLocalError`
because the assignment makes the name local throughout the function. The behavior is documented and
reproducible.

**Feature box.** **The measure.** Print the recursion limit and trace a recursive call’s depth and
frames. State what the trace shows about the stack and what it does not show about memory.

**Debate.** **The Debate: lexical or dynamic scope?** _Settled:_ Python uses lexical scope; a
function’s free names are resolved where the function is defined, not where it is called. _Open:_
how closures, late binding, and module-level state complicate that rule in practice. _The lesson:_
state where a name is defined and which frame owns it; do not rely on call-site context. _The map of
positions:_ lexical scope, dynamic scope, and module-global state, compared on predictability,
testability, and convenience.

**Implications.** Most “name not defined” errors are scope errors, not spelling errors. Reading the
frames in a traceback is a transferable skill.

**Summary and exercises.** Five bullets: namespaces; LEGB; frames and the stack; `global` and
`nonlocal`; recursion. Ten exercises: predict name resolution; repair an `UnboundLocalError`; trace
a recursive call; rewrite a global mutation as a parameter; measure recursion depth; and explain a
traceback frame by frame.

**Further reading.** Python’s execution-model reference; the `sys` recursion-limit documentation; a
chapter on scope from a programming-languages text; a short essay on closures; one note on recursion
and stack limits.

**Visuals and tables.** `ch11-figure-01` (Figure 2), call stack frames for a three-function example.

**Modules.** Standard computing set; feature box is **The measure.**; debate as above; no omissions.

**Backward connection.** Chapter 10 bound arguments to parameters; this chapter explains where those
names live during the call.

**Next-unit hand-off.** A function with a clear interface and a known scope can still be wrong.
Chapter 12 turns its behavior into executable evidence.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 6.5 Chapter 12 — Testing Functions with Evidence

**File:** [`body/03-part/04-chapter-12.md`](body/03-part/04-chapter-12.md)

**Guiding question.** How do you know a function is correct, and what can a test actually prove?

**Provisional claim.** A test is an executable claim about behavior; example tests, boundary tests,
and assertions provide evidence but never prove a universal claim.

**Coverage and exclusions.** `assert`, doctest, `unittest` as the standard-library test runner, test
cases, boundaries, equivalence classes, regression tests, test naming, and an introduction to
coverage. Excludes the full testing discipline (Book 13), property-based testing in depth, and
formal verification.

**Planned sections.**

1. **A test is a claim.** Arrange, act, assert; expected versus actual; a useful failure message.
2. **Choosing cases.** Typical, boundary, invalid, and adversarial inputs; equivalence classes; the
   leap-year function as a running case.
3. **Writing tests in Python.** `assert`, doctest, and a first `unittest` file; running tests from
   the command line; one test per behavior.
4. **What tests cannot prove.** Finite samples, specification gaps, and coverage as execution rather
   than correctness.
5. **The Debate: example-based or property-based testing?** What is settled, what is open, the
   lesson, and the map of positions.

**Opening.** A leap-year function passes the one example the author tried and fails for 1900. The
failure is a boundary case, not a coding typo.

**Feature box.** **The code.** Turn a manual check into a `unittest` file, run it, show a failure,
fix the function, and rerun. State the Python version and command.

**Debate.** **The Debate: example-based or property-based testing?** _Settled:_ examples document
specific behavior; properties state a general relation and generate many cases; both are evidence
with limits. _Open:_ which finds more defects per unit of effort for a beginner’s code. _The
lesson:_ use examples for the contract and properties for the invariants; neither replaces a
specification. _The map of positions:_ example-first testing, property-first testing, and formal
verification, compared on setup cost, coverage, and diagnostic value.

**Implications.** A test suite is a record of what the programmer believed and checked. It is not a
certificate, but it is far better than memory.

**Summary and exercises.** Five bullets: tests as claims; case selection; `assert` and `unittest`;
coverage limits; example versus property. Ten exercises: write three tests for a function; find a
missing boundary; turn a bug report into a regression test; write a doctest; measure coverage on a
small module; and design a property for a sorting function.

**Further reading.** Python’s `unittest` documentation; the `doctest` documentation; a chapter on
boundary-value analysis; an introduction to property-based testing; Book 13 for the full treatment.

**Visuals and tables.** None. Test output appears as code listings; no display table.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapter 11 explained the call and its frames; this chapter makes claims
about what the call returns.

**Next-unit hand-off.** The tested function in this chapter manipulates text. Chapter 13 asks what
text is and why its representation causes surprises.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 6.6 Part 3 conclusion

**File:** [`body/03-part/05-part-conclusion.md`](body/03-part/05-part-conclusion.md)

**Purpose.** Harvest the part’s claims and give the reader a “you can now” list: define a function
with a contract, choose an interface, trace scope and the call stack, and write tests that state
expected behavior. Bridge to data by noting that every function so far has operated on scalars or
simple text.

**Contents.** Three movements: functions as contracts; scope and frames; tests as evidence. End with
the question of data representation. No new evidence.

**Word target.** 500 body words, 1 text page.

---

## 7. Part 4 — Data and Collections

### 7.1 Part framing

**Directory:** [`body/04-part/`](body/04-part/)

**Purpose.** Teach the built-in data shapes that carry most Python programs: strings, lists, tuples
and records, dictionaries, and sets. Show that choosing a collection is a design decision with
consequences for correctness and cost.

**Chapters:** 13–17.

**Part argument.** The shape of the data determines which operations are simple, which are awkward,
and which are wrong. A string is not a list of characters in every sense; a list is not a record; a
dictionary is not an ordered sequence; a set is not a multiset. Choosing the representation is the
first design act after understanding the problem.

**Part introduction.**
[`body/04-part/00-part-introduction.md`](body/04-part/00-part-introduction.md), 1,000 words. State
the part’s question, the representation-as-design theme, and the route through Chapters 13–17. Do
not summarize every chapter.

**Part conclusion.** [`body/04-part/06-part-conclusion.md`](body/04-part/06-part-conclusion.md), 500
words. Harvest the part’s claims, give a “you can now” checklist for choosing and combining
collections, and bridge to persistence. No new evidence.

**Word targets.** Part introduction 1,000 words; Part conclusion 500 words; five chapters at 7,500
words each. Part total 39,000 words.

**Hand-off.** Chapter 17 ends with a program that holds its data in memory and loses it when the
process exits; Chapter 18 asks how to split the program into modules, and Chapter 19 asks how to
persist the data.

### 7.2 Chapter 13 — Strings and Text

**File:** [`body/04-part/01-chapter-13.md`](body/04-part/01-chapter-13.md)

**Guiding question.** What is text in Python, and why do encoding and indexing surprises happen?

**Provisional claim.** A Python `str` is a sequence of Unicode code points; text handling requires
separating characters, bytes, and display.

**Coverage and exclusions.** String literals, indexing and slicing, methods, f-strings, Unicode code
points, `encode` and `decode`, normalization, and common text tasks. Excludes regular expressions
(Book 05), file encoding in depth (Chapter 19), and CSV parsing (Chapter 21).

**Planned sections.**

1. **Strings are sequences.** Indexing, slicing, immutability, iteration, and the difference between
   a character and a code point.
2. **The method toolbox.** `split`, `join`, `strip`, `replace`, `find`, `startswith`, case
   operations, and formatting; return values and non-mutating behavior.
3. **Unicode, bytes, and encoding.** Code points, UTF-8, `encode` and `decode`, `len` surprises,
   normalization, and a first `UnicodeDecodeError`.
4. **Building and parsing text.** F-strings, quoting, escaping, and a small parser; when `split` is
   the wrong parser.
5. **The Debate: characters or bytes?** What is settled, what is open, the lesson, and the map of
   positions.

**Opening.** A name with an accented character has a different `len` after normalization, and a CSV
field fails to decode under one encoding but not another. The examples are documented Unicode
behavior.

**Feature box.** **The measure.** Compare `len`, `encode`, and a grapheme count for a few strings;
show the bytes and the code points. State what the count depends on and what it does not measure.

**Debate.** **The Debate: characters or bytes?** _Settled:_ Python `str` stores code points, while
files and networks carry bytes; an encoding maps between them. _Open:_ which abstraction is right
for user-visible text, where grapheme clusters and normalization cross code-point boundaries. _The
lesson:_ state the layer you are counting at; do not compare lengths across layers. _The map of
positions:_ code-point-first, grapheme-first, and bytes-first models, compared on correctness for
display, storage, and protocol work.

**Implications.** Most “weird text” bugs are layer confusions. Naming the layer is the fix.

**Summary and exercises.** Five bullets: strings as sequences; methods; Unicode and bytes;
formatting; parsing limits. Ten exercises: slice a string; normalize and compare; decode a byte
sequence; count code points versus bytes; parse a simple record; format a table as text; and test an
accented string round trip.

**Further reading.** Python’s text-sequence reference; the Unicode tutorial; the `unicodedata`
documentation; a short guide to UTF-8; one chapter on text processing from a programming text.

**Visuals and tables.** None. The code-point and byte layers are explained in prose and a code
listing; a diagram would not add a spatial argument.

**Modules.** Standard computing set; feature box is **The measure.**; debate as above; no omissions.

**Backward connection.** Chapter 12 tested functions over text; this chapter explains the
representation those functions manipulate.

**Next-unit hand-off.** Text is a sequence, but many problems need a mutable sequence of arbitrary
values. Chapter 14 introduces lists.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 7.3 Chapter 14 — Lists and Sequences

**File:** [`body/04-part/02-chapter-14.md`](body/04-part/02-chapter-14.md)

**Guiding question.** How do you store an ordered collection that changes, and what happens when two
names share it?

**Provisional claim.** A list is a mutable sequence of references; its operations are powerful, but
mutation and aliasing must be tracked.

**Coverage and exclusions.** Creation, indexing and slicing, methods, iteration, sorting, copying,
nested lists, list comprehensions, and mutation during iteration. Excludes tuples and records
(Chapter 15), the full memory model (Chapter 25), and cost analysis (Chapter 26).

**Planned sections.**

1. **A list is an ordered, mutable collection.** Literals, indexing, slicing, length, and the
   difference between a slice and a view.
2. **Growing, shrinking, and sorting.** `append`, `extend`, `insert`, `remove`, `pop`, `sort`, and
   `sorted`; return values; in-place versus new-object operations.
3. **Aliasing and copying.** Two names, one list; `copy`, slicing, and the first nested-list
   surprise; why `b = a` is not a copy.
4. **Iterating while mutating.** Why removing items in a `for` loop skips elements; building a new
   list instead; a safe deletion pattern.
5. **The Debate: mutable or immutable sequences?** What is settled, what is open, the lesson, and
   the map of positions.

**Opening.** Removing failing scores inside a `for` loop skips every other failing score because the
list shifts under the iterator. The behavior is documented and reproducible.

**Feature box.** **The code.** Trace the mutation bug with indices and values, then rewrite it as a
comprehension and as a filter. Compare the results and the test cases.

**Debate.** **The Debate: mutable or immutable sequences?** _Settled:_ mutable lists make local
updates efficient; immutable sequences make sharing and reasoning about change easier. _Open:_ how
much immutability a beginner program should adopt, and where copying cost matters. _The lesson:_
make mutation intentional and local; do not share a mutable list without a stated ownership rule.
_The map of positions:_ mutable-first, immutable/persistent, and copy-on-write designs, compared on
update cost, aliasing risk, and clarity.

**Implications.** A list is not a value in the mathematical sense; it is an object that can change.
Most aliasing bugs begin with that confusion.

**Summary and exercises.** Five bullets: list operations; in-place versus new; aliasing; mutation
during iteration; comprehension trade-offs. Ten exercises: predict list aliasing; copy a nested list
correctly; remove items safely; sort by a key; write a comprehension; test an empty list; and
explain the difference between `sort` and `sorted`.

**Further reading.** Python’s list and sequence reference; the sorting how-to; a chapter on mutable
data structures; a short note on persistent data structures; one style guide’s advice on
comprehensions.

**Visuals and tables.** None. Aliasing is introduced in prose; the full name-and-object diagrams
appear in Chapter 25.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapter 13 treated strings as immutable sequences; this chapter adds
mutation and aliasing.

**Next-unit hand-off.** A list is positional and homogeneous in intent, but some data has a fixed
shape. Chapter 15 introduces tuples and named records.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 7.4 Chapter 15 — Tuples, Unpacking, and Records

**File:** [`body/04-part/03-chapter-15.md`](body/04-part/03-chapter-15.md)

**Guiding question.** When is a fixed group of values better than a list, and how do you keep
positional data readable?

**Provisional claim.** A tuple is an immutable sequence; unpacking and named records make
fixed-shape data explicit and prevent positional confusion.

**Coverage and exclusions.** Tuple literals, immutability, hashing, unpacking, starred targets,
multiple return values, `namedtuple`, a first `dataclass`, and choosing between positional, keyed,
and nominal records. Excludes classes in depth (Book 05) and serialization (Chapter 21).

**Planned sections.**

1. **Tuples as fixed-shape values.** Literals, parentheses, immutability, hashability, and the
   single-element comma.
2. **Unpacking.** Assignment, starred targets, function returns, and loop unpacking; when unpacking
   improves or obscures a line.
3. **Named records.** `namedtuple`, `dataclass`, field names, defaults, and equality; what each buys
   over a plain tuple.
4. **Choosing a record shape.** Positional tuples, keyed dictionaries, and nominal classes; a short
   decision procedure.
5. **The Debate: tuples, dictionaries, or classes for records?** What is settled, what is open, the
   lesson, and the map of positions.

**Opening.** A CSV row is stored as a five-element tuple; a later column insertion silently shifts
every field. The example shows why positional data needs a name.

**Feature box.** **The tradeoff.** Convert the positional tuple into a `namedtuple` and then a
`dataclass`. Compare readability, validation, memory, and change cost.

**Debate.** **The Debate: tuples, dictionaries, or classes for records?** _Settled:_ tuples are
positional and immutable; dictionaries are keyed and flexible; classes give names, behavior, and
validation. _Open:_ how much structure a small script needs before a class is justified. _The
lesson:_ make the record’s field names explicit when more than one field is read by position. _The
map of positions:_ lightweight tuples, schema dictionaries, named tuples, and dataclasses, compared
on clarity, validation, and ceremony.

**Implications.** Positional data is a debt that comes due when the shape changes. Naming the fields
is usually cheaper than debugging the shift.

**Summary and exercises.** Five bullets: tuple semantics; unpacking; named records; record choices;
immutability. Ten exercises: unpack a tuple; return multiple values; convert a tuple to a
`namedtuple`; add validation to a `dataclass`; compare equality; and design a record for a library
hold.

**Further reading.** Python’s tuple reference; the `collections.namedtuple` documentation; the
`dataclasses` documentation; a chapter on record types from a programming-languages text; one note
on tuple packing and unpacking.

**Visuals and tables.** None. The record comparison is a short prose decision procedure, not a
display table.

**Modules.** Standard computing set; feature box is **The tradeoff.**; debate as above; no
omissions.

**Backward connection.** Chapter 14 used lists for ordered, changing data; this chapter adds
fixed-shape and named records.

**Next-unit hand-off.** Records answer “what fields does this value have?” Chapter 16 answers “how
do I look up a value by key, and how do I keep only unique values?”

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 7.5 Chapter 16 — Dictionaries and Sets

**File:** [`body/04-part/04-chapter-16.md`](body/04-part/04-chapter-16.md)

**Guiding question.** How do you look up a value by key, and when is a set the right shape?

**Provisional claim.** Dictionaries map hashable keys to values; sets store unique hashable
elements; both trade sorted order and memory for fast lookup.

**Coverage and exclusions.** Dictionary literals, lookup, `get`, update, deletion, iteration,
comprehensions, `Counter` and `defaultdict` as standard-library tools, sets, set operations,
hashability, and `KeyError`. Excludes the cost model in depth (Chapter 26) and data modeling
(Chapter 17).

**Planned sections.**

1. **Keys and values.** Dictionary literals, lookup, insertion order, `KeyError`, and `get` with a
   default.
2. **Counting and grouping.** `Counter`, `defaultdict`, and manual loops; a word-count example built
   in three ways.
3. **Sets and membership.** Uniqueness, set operations, deduplication, hashability, and the
   difference between a set and a multiset.
4. **Iterating and transforming.** `keys`, `values`, `items`, comprehensions, sorting, and nested
   dictionaries.
5. **The Debate: hash tables or balanced trees?** What is settled, what is open, the lesson, and the
   map of positions.

**Opening.** A word count crashes on the first word because the key is missing. Replacing the direct
lookup with `get` or `Counter` fixes the crash; the choice changes the rest of the program.

**Feature box.** **The measure.** Compare list membership and set membership at several sizes, and
dictionary lookup with a missing key. State the Python version, hardware, input sizes, and
repetitions.

**Debate.** **The Debate: hash tables or balanced trees?** _Settled:_ hash tables give average
constant-time lookup and are the default mapping in Python; balanced trees give ordered operations
and predictable worst-case bounds. _Open:_ when adversarial keys, ordering requirements, or memory
limits make a tree or a hybrid the better choice. _The lesson:_ state the operations and the threat
model before choosing a map. _The map of positions:_ hash-first, tree-first, and hybrid designs,
compared on average cost, worst case, order, and memory.

**Implications.** A dictionary is a model of a lookup table, not a universal container. A set is a
model of membership, not a list without duplicates.

**Summary and exercises.** Five bullets: dictionary lookup; counting and grouping; sets; iteration;
hashability. Ten exercises: count words; group records by field; deduplicate a list; compare set
operations; handle a missing key; explain an unhashable key error; and test a dictionary with an
empty input.

**Further reading.** Python’s mapping and set references; the `collections` documentation; a chapter
on hash tables from an algorithms text; a note on hash flooding and adversarial keys; one style
guide’s advice on `defaultdict`.

**Visuals and tables.** None. The operation comparison is prose and code; Appendix A owns the
consolidated collection table.

**Modules.** Standard computing set; feature box is **The measure.**; debate as above; no omissions.

**Backward connection.** Chapter 15 named the fields of one record; this chapter connects many
records by key and tests membership.

**Next-unit hand-off.** The program now has several collection types. Chapter 17 asks how to choose
among them and how to combine them without losing the structure.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 7.6 Chapter 17 — Choosing and Combining Collections

**File:** [`body/04-part/05-chapter-17.md`](body/04-part/05-chapter-17.md)

**Guiding question.** Given a problem, how do you choose the data shape, and how do you combine
collections without losing track of structure?

**Provisional claim.** The operations a program needs determine the collection; nested collections
model relationships, but each nesting level adds a lookup and a failure mode.

**Coverage and exclusions.** Collection comparison, nested lists and dictionaries, list-of-dicts and
dict-of-lists, records, iteration patterns, JSON-like data, and a preview of cost. Excludes advanced
algorithms (Book 04), databases (Book 08), and serialization details (Chapter 21).

**Planned sections.**

1. **Start from the operations.** Lookup, order, uniqueness, mutation, and ordering; a decision
   procedure that starts with the question the program asks.
2. **Nested structures.** List of dictionaries, dictionary of lists, and records inside lists;
   access paths and missing keys.
3. **Modeling a small dataset.** A set of readings or books; normalize versus nest; a worked example
   with three operations.
4. **Refactoring the shape.** When a list of tuples becomes a dictionary; preserving behavior with
   tests; the cost of a late change.
5. **The Debate: asymptotic cost or constant factors?** What is settled, what is open, the lesson,
   and the map of positions.

**Opening.** A phone book stored as a list scans 100,000 entries; a dictionary answers one lookup.
The example is measured in Stage 3 and reported with its environment.

**Feature box.** **The tradeoff.** Choose a shape for the reading log and justify it against three
operations: add a record, find by title, and list by rating. Compare a list of dictionaries with a
dictionary keyed by title.

**Debate.** **The Debate: asymptotic cost or constant factors?** _Settled:_ asymptotic growth
predicts behavior at scale, while constants and memory access dominate at small sizes. _Open:_ which
should drive a beginner’s first choice, and when measurement should override the model. _The
lesson:_ state the input size and the operation, then choose the simplest structure that meets the
requirement. _The map of positions:_ complexity-first, benchmark-first, and profile-first
approaches, compared on prediction, effort, and risk.

**Implications.** A data shape is an interface to every function that touches it. Changing it late
is expensive; choosing it deliberately is cheap.

**Summary and exercises.** Five bullets: operations-first choice; nested structures; modeling;
refactoring the shape; cost preview. Ten exercises: choose a collection for five scenarios; flatten
a nested structure; convert a list of tuples to a dictionary; write a lookup with a missing key;
compare two shapes; and design a test that would catch a shape change.

**Further reading.** Python’s built-in types overview; a chapter on data modeling from a programming
text; a short introduction to JSON data shapes; an algorithms chapter on choosing data structures;
one case study of a data-shape refactor.

**Visuals and tables.** Ch. 17, Table 1, “Choosing a collection from the operations you need,”
supported by `data/ch17/`. The table compares list, tuple, dictionary, and set on lookup, order,
uniqueness, and mutation.

**Modules.** Standard computing set; feature box is **The tradeoff.**; debate as above; no
omissions.

**Backward connection.** Chapters 13–16 introduced each collection; this chapter compares them and
combines them.

**Next-unit hand-off.** The program holds its data in memory and loses it when the process exits.
Chapter 18 splits the program into modules; Chapter 19 persists the data.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 7.7 Part 4 conclusion

**File:** [`body/04-part/06-part-conclusion.md`](body/04-part/06-part-conclusion.md)

**Purpose.** Harvest the part’s claims and give the reader a “you can now” list: choose a string,
list, tuple, record, dictionary, or set from the operations required; combine them without losing
structure; and explain the trade-offs. Bridge to persistence by noting that all of this data
disappears at process exit.

**Contents.** Three movements: representation as design; the collection menu; nested structures and
their costs. End with the persistence problem. No new evidence.

**Word target.** 500 body words, 1 text page.

---

## 8. Part 5 — Structure and Persistence

### 8.1 Part framing

**Directory:** [`body/05-part/`](body/05-part/)

**Purpose.** Make programs outlive one session and one file. Modules organize code, files persist
data, exceptions make failure explicit, structured formats carry data between programs, and
multi-file design keeps the boundaries testable.

**Chapters:** 18–22.

**Part argument.** A program that only works once, in memory, on one machine, is a demonstration.
Persistence and structure introduce new failure modes: import side effects, encoding errors, partial
writes, swallowed exceptions, and circular dependencies. Each is a boundary that can be designed and
tested.

**Part introduction.**
[`body/05-part/00-part-introduction.md`](body/05-part/00-part-introduction.md), 1,000 words. State
the part’s question, the boundary theme, and the route through Chapters 18–22. Do not summarize
every chapter.

**Part conclusion.** [`body/05-part/06-part-conclusion.md`](body/05-part/06-part-conclusion.md), 500
words. Harvest the part’s claims, give a “you can now” checklist for modules, files, errors,
formats, and multi-file design, and bridge to correctness and cost. No new evidence.

**Word targets.** Part introduction 1,000 words; Part conclusion 500 words; five chapters at 7,500
words each. Part total 39,000 words.

**Hand-off.** Chapter 22 ends with a multi-file program whose boundaries are clear but whose
behavior is only lightly tested. Part 6 makes testing, memory, and cost explicit.

### 8.2 Chapter 18 — Modules, Packages, and the Standard Library

**File:** [`body/05-part/01-chapter-18.md`](body/05-part/01-chapter-18.md)

**Guiding question.** How do you split a program into files without creating a tangle of imports?

**Provisional claim.** A module is a namespace in a file; a package is a directory of modules;
imports form a dependency graph, and `__name__` distinguishes running from importing.

**Coverage and exclusions.** Import forms, aliases, `__name__ == "__main__"`, the module search
path, packages, `__init__.py`, a guided standard-library tour, an introduction to virtual
environments and `pip`, reading documentation, and circular imports. Excludes dependency management
in depth (Appendix B and Book 15) and distribution/packaging.

**Planned sections.**

1. **Modules are namespaces.** `import`, `from ... import`, aliases, and what executes at import
   time; the difference between a module and a name.
2. **Running versus importing.** `__name__`, `main()`, import side effects, and why a demo should
   not run when a module is imported.
3. **Packages and the import graph.** Directory layout, `__init__.py`, absolute and relative
   imports, and a circular-import failure.
4. **The standard library as a tool cabinet.** A guided tour of `pathlib`, `sys`, `os`, `json`,
   `csv`, `datetime`, `random`, and `statistics`; how to read the documentation and check the
   version.
5. **The Debate: standard library or third-party dependency?** What is settled, what is open, the
   lesson, and the map of positions.

**Opening.** A module prints a banner when imported, so importing it to reuse one function runs the
demo again. The behavior is documented Python import semantics; the fix is a `main()` guard.

**Feature box.** **The code.** Build a small package with two modules and draw its import graph.
Show what executes on import, what executes on run, and why the direction of the arrows matters.

**Debate.** **The Debate: standard library or third-party dependency?** _Settled:_ a dependency adds
capability but also version, license, security, and maintenance costs. _Open:_ when the standard
library is sufficient and when the ecosystem’s implementation is better tested. _The lesson:_
evaluate the dependency’s cost and the problem’s lifetime, not its popularity. _The map of
positions:_ standard-library-first, ecosystem-first, and vendoring/minimal-dependency approaches,
compared on supply-chain risk, maintenance, and time to a working program.

**Implications.** Every import is a dependency, including the ones that ship with Python. Naming the
dependency and its version is part of reproducibility.

**Summary and exercises.** Five bullets: modules as namespaces; run versus import; packages and
cycles; the standard library; dependency trade-offs. Ten exercises: create a module; add a `main()`
guard; build a package; induce and repair a circular import; use `pathlib` and `json`; read a
documentation page; and write a dependency note for a small project.

**Further reading.** Python’s module and package tutorials; the import-system reference; the
standard-library index; the `venv` and `pip` documentation; a short guide to software supply-chain
risk.

**Visuals and tables.** `ch18-figure-01` (Figure 3), the package and import graph.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapter 17 combined collections inside one program; this chapter splits the
program into named units.

**Next-unit hand-off.** A module can organize code, but the data still disappears at exit. Chapter
19 writes it to a file.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 8.3 Chapter 19 — Reading and Writing Files

**File:** [`body/05-part/02-chapter-19.md`](body/05-part/02-chapter-19.md)

**Guiding question.** How does a program persist data beyond one run, and how do file operations
fail?

**Provisional claim.** A file is an ordered byte stream interpreted through an encoding; explicit
paths, modes, encodings, and context managers make persistence reliable.

**Coverage and exclusions.** Paths and the working directory, `pathlib`, text versus binary, file
modes, encoding, `with`, line iteration, writing and appending, atomic replacement, and common file
errors. Excludes CSV and JSON structure (Chapter 21) and databases (Book 08).

**Planned sections.**

1. **Paths and the working directory.** Relative and absolute paths, `pathlib`, portability, and the
   difference between the path a program sees and the path a user expects.
2. **Opening, reading, and closing.** Modes, encoding, `with`, line iteration, and resource leaks;
   why relying on garbage collection is not a file-closing strategy.
3. **Writing safely.** Write versus append, newline handling, flush, atomic replacement, and
   backups; what happens when the process dies mid-write.
4. **When files fail.** Missing file, permission denied, wrong encoding, disk full, and concurrent
   modification; handling at the boundary and preserving the traceback.
5. **The Debate: text or binary formats?** What is settled, what is open, the lesson, and the map of
   positions.

**Opening.** A program opens a UTF-8 file with the platform default encoding and raises
`UnicodeDecodeError` on an accented name. The behavior depends on the platform; the fix is an
explicit encoding.

**Feature box.** **The code.** Read a file line by line, count records, write a cleaned copy with an
explicit encoding, and replace the original atomically. Show the failure path and the backup.

**Debate.** **The Debate: text or binary formats?** _Settled:_ text is portable and inspectable when
the encoding is explicit; binary is compact and preserves exact values. _Open:_ which is appropriate
for configuration, interchange, and long-term storage. _The lesson:_ choose by the consumer, the
failure mode, and the need to inspect the data. _The map of positions:_ text-first, binary-first,
and database-first approaches, compared on portability, size, precision, and recovery.

**Implications.** A file write is not complete when the function returns; it is complete when the
data is flushed and the replacement is atomic. Persistence is a failure-handling problem as much as
a storage problem.

**Summary and exercises.** Five bullets: paths; open and close; writing safely; file failures; text
versus binary. Ten exercises: read a file with an explicit encoding; count lines; write a copy;
append a record; handle a missing file; replace atomically; and test a round trip.

**Further reading.** Python’s `pathlib` and file-object documentation; the `io` module overview; a
chapter on file systems from an operating-systems text (Book 06); a short guide to atomic file
replacement; one note on newline handling across platforms.

**Visuals and tables.** None. The file lifecycle is described in prose and code; a diagram would
duplicate the listing.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapter 18 organized code into modules; this chapter gives the program data
that survives a restart.

**Next-unit hand-off.** A file operation can fail at any point. Chapter 20 makes failure a
first-class part of the program.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 8.4 Chapter 20 — Errors, Exceptions, and Failure

**File:** [`body/05-part/03-chapter-20.md`](body/05-part/03-chapter-20.md)

**Guiding question.** When something goes wrong, how should a program fail?

**Provisional claim.** An exception is a structured failure that unwinds the stack until a handler;
catching, raising, and translating exceptions are design decisions.

**Coverage and exclusions.** The exception hierarchy, tracebacks, `try`/`except`/`else`/`finally`,
`raise`, exception chaining, custom exceptions, EAFP versus LBYL, broad catches, cleanup, and exit
codes. Excludes systematic testing (Chapter 24) and security failure analysis (Book 14).

**Planned sections.**

1. **Failure has a type and a path.** Exception objects, tracebacks, stack unwinding, and the
   difference between an error, a fault, and a failure.
2. **Handling what you can fix.** Specific `except` clauses, `else`, `finally`, and cleanup;
   handling at the level that has enough context.
3. **Raising and translating.** `raise`, `raise ... from`, custom exceptions, and validation at
   module boundaries.
4. **Bad handling.** Bare `except`, swallowing, logging without action, retry storms, and catching
   an exception to return a misleading default.
5. **The Debate: exceptions or error values?** What is settled, what is open, the lesson, and the
   map of positions.

**Opening.** An `except Exception: pass` hides a typo, and the program returns a plausible but wrong
answer. The behavior is documented; the bug is the handler, not the exception.

**Feature box.** **The tradeoff.** Compare a function that returns `None` on failure with one that
raises a specific exception. Show the caller code and the tests for each.

**Debate.** **The Debate: exceptions or error values?** _Settled:_ exceptions separate the happy
path from failure and cannot be ignored silently; error values make failure explicit in the type and
force a decision at each call. _Open:_ which is clearer for a given language, team, and failure
frequency. _The lesson:_ use the mechanism the language and its callers expect, and never swallow a
failure without a stated recovery. _The map of positions:_ exception-first, result-type-first, and
abort/panic designs, compared on visibility, boilerplate, and composability.

**Implications.** A program’s failure behavior is part of its interface. Tests should exercise the
failure paths, not only the success path.

**Summary and exercises.** Five bullets: exception types and paths; handling; raising and chaining;
bad handling; exceptions versus values. Ten exercises: read an exception hierarchy; catch a specific
error; add `else` and `finally`; translate a low-level error; design a custom exception; test a
failure path; and rewrite a swallowed exception.

**Further reading.** Python’s exception reference; the `try` statement reference; PEP 3134 on
exception chaining; a chapter on error handling from a software-engineering text; one note on the
cost of exceptions.

**Visuals and tables.** None. The unwinding path is shown in a traceback listing, not a display
table.

**Modules.** Standard computing set; feature box is **The tradeoff.**; debate as above; no
omissions.

**Backward connection.** Chapter 19 introduced file failures; this chapter generalizes failure
handling to the whole program.

**Next-unit hand-off.** Files carry bytes, but programs need records with fields and types. Chapter
21 introduces CSV, JSON, and configuration formats.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 8.5 Chapter 21 — Structured Data: CSV, JSON, and Configuration

**File:** [`body/05-part/04-chapter-21.md`](body/05-part/04-chapter-21.md)

**Guiding question.** How do you move data between programs without losing its shape or meaning?

**Provisional claim.** CSV, JSON, and configuration files encode different structures; parsing
without a schema and validation turns data errors into program errors.

**Coverage and exclusions.** The `csv` module, the `json` module, configuration files, schema and
validation, types after parsing, missing fields, encoding, and versioning. Excludes databases (Book
08), web APIs (Book 10), and a full treatment of YAML or TOML.

**Planned sections.**

1. **Data has a shape.** Records, tables, and trees; what each format preserves and what it loses.
2. **CSV: rows, headers, and quoting.** `csv.reader` and `DictReader`, dialects, type conversion,
   and validation.
3. **JSON: nested documents.** `json.loads` and `dumps`, the type mapping, missing keys, and schema
   checks.
4. **Configuration and versioning.** Configuration versus data, defaults, validation, migrations,
   and a version field.
5. **The Debate: schema on read or schema on write?** What is settled, what is open, the lesson, and
   the map of positions.

**Opening.** Splitting a CSV line on commas breaks on a quoted address field. The `csv` module
handles the quoting that the naive parser ignores.

**Feature box.** **The code.** Parse a small CSV into records, validate the fields, convert types,
and write JSON. Show a malformed row and the error message the program produces.

**Debate.** **The Debate: schema on read or schema on write?** _Settled:_ a schema must be enforced
somewhere, or every consumer invents its own assumptions. _Open:_ whether the producer should
validate before writing or the consumer should validate before use, and how versioning changes the
answer. _The lesson:_ put the schema where it can be enforced and tested; do not let it live only in
documentation. _The map of positions:_ schema-on-write, schema-on-read, and contract-test
approaches, compared on safety, flexibility, and migration cost.

**Implications.** A parsed row is not a record until its fields are validated. Most data bugs are
type or presence bugs wearing a disguise.

**Summary and exercises.** Five bullets: data shapes; CSV; JSON; configuration; schema location. Ten
exercises: parse a quoted CSV; validate a missing field; convert a numeric column; write JSON; read
a config file; version a schema; and test a malformed record.

**Further reading.** Python’s `csv` and `json` documentation; the configuration-file documentation
for the chosen standard-library format; a chapter on data validation; a short guide to schema
design; one case study of a format migration.

**Visuals and tables.** Ch. 21, Table 1, “CSV, JSON, and configuration formats compared,” supported
by `data/ch21/`.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapter 20 made failure explicit; this chapter makes malformed data a
failure the program can detect and report.

**Next-unit hand-off.** The program now reads, validates, and stores data. Chapter 22 divides these
responsibilities across modules.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 8.6 Chapter 22 — Designing a Multi-File Program

**File:** [`body/05-part/05-chapter-22.md`](body/05-part/05-chapter-22.md)

**Guiding question.** How do you divide a program into modules with clear responsibilities?

**Provisional claim.** A multi-file program is a set of boundaries; dependencies should point toward
stable logic, and I/O should sit at the edges.

**Coverage and exclusions.** Responsibilities, interfaces, dependency direction, layered and
feature-based layouts, `main`, configuration, avoiding cycles, package layout, and testing seams.
Excludes large-scale architecture (Book 11), web frameworks (Book 10), and deployment (Book 15).

**Planned sections.**

1. **Boundaries and responsibilities.** Cohesion, coupling, naming, and a module’s public surface.
2. **Dependency direction.** Stable logic at the center; I/O at the edges; why a cycle is a design
   warning.
3. **A layered layout.** `cli`, `service`, `storage`, and `model`; where tests attach; what each
   layer may import.
4. **Refactoring a single file into modules.** A step-by-step move with tests after each step; when
   to stop splitting.
5. **The Debate: layers or features?** What is settled, what is open, the lesson, and the map of
   positions.

**Opening.** A 600-line single-file script mixes command-line parsing, business rules, file I/O, and
formatting. Three responsibilities are tangled; a proposed split shows what each boundary would
isolate.

**Feature box.** **The tradeoff.** Compare a layer-first and a feature-first layout for the reading
log on change cost, testability, and navigation.

**Debate.** **The Debate: layered or feature-based modules?** _Settled:_ boundaries reduce coupling
and make tests easier to place; a cycle usually signals a missing abstraction. _Open:_ whether to
split by technical layer or by user-facing feature, especially as a program grows. _The lesson:_
choose the axis that changes together, and keep dependencies pointing toward the stable logic. _The
map of positions:_ layered architecture, feature modules, and hexagonal/ports-and-adapters designs,
compared on isolation, ceremony, and change cost.

**Implications.** A module boundary is a promise about what will not change. Every import is a
dependency that must be justified.

**Summary and exercises.** Five bullets: responsibilities; dependency direction; layered layout;
refactoring into modules; layer versus feature. Ten exercises: identify responsibilities in a
script; draw an import graph; break a cycle; move I/O behind an interface; write a `main` module;
and test one layer in isolation.

**Further reading.** Python’s package tutorial; a chapter on modular design from a
software-engineering text; a short guide to dependency direction; one case study of a monolith
split; Book 11 for the larger treatment.

**Visuals and tables.** None. The layered layout is described in prose and a directory tree; the
capstone architecture figure in Chapter 28 carries the visual argument for the final system.

**Modules.** Standard computing set; feature box is **The tradeoff.**; debate as above; no
omissions.

**Backward connection.** Chapter 21 produced validated records; this chapter decides where parsing,
validation, storage, and presentation live.

**Next-unit hand-off.** The boundaries are clear, but the behavior is only lightly tested. Part 6
makes correctness, memory, and cost explicit.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 8.7 Part 5 conclusion

**File:** [`body/05-part/06-part-conclusion.md`](body/05-part/06-part-conclusion.md)

**Purpose.** Harvest the part’s claims and give the reader a “you can now” list: create and import
modules, persist data with explicit encodings, handle exceptions at the right boundary, validate
CSV/JSON/configuration data, and split a program into testable modules. Bridge to correctness and
cost.

**Contents.** Three movements: modules and dependencies; persistence and failure; structured data
and boundaries. End with the question of evidence and cost. No new evidence.

**Word target.** 500 body words, 1 text page.

---

## 9. Part 6 — Correctness, Memory, and Cost

### 9.1 Part framing

**Directory:** [`body/06-part/`](body/06-part/)

**Purpose.** Make correctness and cost explicit properties that can be argued about and measured.
Design from requirements, test with a strategy, model references and mutability, measure growth, and
refactor without changing behavior.

**Chapters:** 23–27.

**Part argument.** A program that runs once is not necessarily correct, and a program that is
correct on small inputs is not necessarily usable on large ones. Correctness is a relation between a
specification and behavior; cost is a function of input size under a stated model. Both require
evidence, and both improve when the code is structured for change.

**Part introduction.**
[`body/06-part/00-part-introduction.md`](body/06-part/00-part-introduction.md), 1,000 words. State
the part’s question, the evidence-and-model theme, and the route through Chapters 23–27. Do not
summarize every chapter.

**Part conclusion.** [`body/06-part/06-part-conclusion.md`](body/06-part/06-part-conclusion.md), 500
words. Harvest the part’s claims, give a “you can now” checklist for design, testing, memory, cost,
and refactoring, and bridge to the capstone. No new evidence.

**Word targets.** Part introduction 1,000 words; Part conclusion 500 words; five chapters at 7,500
words each. Part total 39,000 words.

**Hand-off.** Chapter 27 ends with a tested, refactored program that is ready to become the
capstone. Chapter 28 turns the accumulated skills into a project brief.

### 9.2 Chapter 23 — Problem Decomposition and Program Design

**File:** [`body/06-part/01-chapter-23.md`](body/06-part/01-chapter-23.md)

**Guiding question.** How do you turn a vague request into a testable program?

**Provisional claim.** Design starts with examples and a specification; decomposition into small,
testable units is how a problem becomes a program.

**Coverage and exclusions.** Requirements, examples, inputs and outputs, edge cases, interfaces,
pseudocode, stepwise refinement, design review, and build order. Excludes project management and
team process (Book 11) and user-interface design (Book 09).

**Planned sections.**

1. **From request to specification.** Ambiguity, examples, acceptance criteria, and the difference
   between a wish and a requirement.
2. **Inputs, outputs, and invariants.** The data model, preconditions and postconditions, and the
   error cases the program must name.
3. **Decomposition.** A top-down sketch and a bottom-up build; interfaces first; deciding what is
   one unit of work.
4. **A design review.** Walk the reading log from requirements to modules; find missing cases;
   revise the plan before coding.
5. **The Debate: top-down or bottom-up?** What is settled, what is open, the lesson, and the map of
   positions.

**Opening.** “Track my reading” has at least five interpretations: a list, a rating log, a queue, a
statistics dashboard, or a recommendation system. The chapter chooses one testable scope and shows
what the others would cost.

**Feature box.** **The tradeoff.** Two decompositions of the same feature; compare testability,
change cost, and the amount of design that must be deferred.

**Debate.** **The Debate: top-down or bottom-up design?** _Settled:_ both directions are useful, and
a design that cannot be tested in small pieces is a warning. _Open:_ when to switch direction and
how much design to do before the first line of code. _The lesson:_ sketch top-down, build bottom-up,
and let tests decide when the design is real. _The map of positions:_ top-down refinement, bottom-up
composition, and evolutionary design, compared on risk, feedback, and rework.

**Implications.** Most failed beginner projects fail at the requirement, not the syntax. A written
specification is a debugging tool for the problem.

**Summary and exercises.** Five bullets: requirements; inputs and outputs; decomposition; design
review; build order. Ten exercises: turn a request into acceptance criteria; identify missing cases;
draw a module sketch; write pseudocode for one unit; review a peer’s design; and plan the first
three tests.

**Further reading.** A chapter on requirements and specification; a short guide to stepwise
refinement; a design-review checklist; one case study of a small project that changed scope; Book 11
for team-scale design.

**Visuals and tables.** None. The design sketch is a directory tree and a list, not a display table.

**Modules.** Standard computing set; feature box is **The tradeoff.**; debate as above; no
omissions.

**Backward connection.** Parts 3–5 built functions, data, and modules; this chapter plans them
before they exist.

**Next-unit hand-off.** A specification is only a claim until tests exercise it. Chapter 24 turns
the acceptance criteria into evidence.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 9.3 Chapter 24 — Testing and Evidence of Correctness

**File:** [`body/06-part/02-chapter-24.md`](body/06-part/02-chapter-24.md)

**Guiding question.** What evidence justifies the claim that a program works?

**Provisional claim.** Tests sample behavior; coverage measures execution; only a specification plus
an argument can support a universal claim, and each form of evidence has limits.

**Coverage and exclusions.** Test levels, unit and integration tests, boundaries, equivalence
classes, regression tests, fixtures, test doubles, coverage, and a preview of mutation testing.
Excludes the full testing discipline (Book 13), formal verification, and performance testing
(Chapter 26).

**Planned sections.**

1. **The claim being tested.** Specification, oracle, expected behavior, and the difference between
   a test and a proof.
2. **A strategy for cases.** Typical, boundary, invalid, and adversarial inputs; equivalence
   classes; risk-based selection.
3. **Test structure and isolation.** Arrange, act, assert; fixtures; determinism; test doubles for
   files and time.
4. **Coverage and its limits.** Line and branch coverage; mutation testing as a stronger diagnostic;
   what a coverage number does not say.
5. **The Debate: coverage as target or diagnostic?** What is settled, what is open, the lesson, and
   the map of positions.

**Opening.** A suite with 100 percent line coverage misses a boundary case, and the bug ships. The
coverage report is accurate and insufficient; the chapter explains why.

**Feature box.** **The measure.** Measure coverage before and after adding boundary tests, then
interpret the change. State the tool, version, and the limits of the metric.

**Debate.** **The Debate: coverage as target or diagnostic?** _Settled:_ coverage shows which code
executed, not which behavior was checked; a high number can coexist with missing assertions. _Open:_
whether a coverage threshold improves a team’s tests or encourages tests written for the metric.
_The lesson:_ use coverage to find untested paths, then judge the assertions by risk. _The map of
positions:_ coverage-driven testing, risk-based testing, and mutation/property-based approaches,
compared on effort, defect detection, and false confidence.

**Implications.** A test suite is a body of evidence with a scope. Saying “the tests pass” without
saying what they cover is an incomplete claim.

**Summary and exercises.** Five bullets: specification and oracle; case strategy; isolation;
coverage limits; evidence claims. Ten exercises: write a boundary suite; add a test double for a
file; measure coverage; find an assertion-free test; design a mutation test; and write a test plan
for one chapter’s capstone feature.

**Further reading.** Book 13 for the full treatment; a chapter on equivalence partitioning and
boundary-value analysis; the `unittest` documentation; an introduction to mutation testing; one
essay on coverage metrics and their misuse.

**Visuals and tables.** None. Coverage output is shown as a code listing; no display table.

**Modules.** Standard computing set; feature box is **The measure.**; debate as above; no omissions.

**Backward connection.** Chapter 23 produced acceptance criteria; this chapter turns them into tests
and states what the tests establish.

**Next-unit hand-off.** A test can pass while two names still share one mutable object. Chapter 25
explains references, identity, and aliasing.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 9.4 Chapter 25 — References, Mutability, and Aliasing

**File:** [`body/06-part/03-chapter-25.md`](body/06-part/03-chapter-25.md)

**Guiding question.** What does assignment actually do, and why do two names sometimes change
together?

**Provisional claim.** Python names refer to objects; mutability determines whether an operation
changes an object in place, and aliasing makes that change visible through every reference.

**Coverage and exclusions.** Object identity, `is` versus `==`, mutability, references, function
arguments, shallow and deep copy, mutable defaults, hashability, and a preview of garbage
collection. Excludes CPython memory layout (Book 03) and performance measurement (Chapter 26).

**Planned sections.**

1. **Names, objects, and identity.** `id`, `is`, `==`, assignment, and the difference between two
   equal objects and one shared object.
2. **Mutable and immutable objects.** In-place operations, rebinding, tuples containing lists, and
   why immutability is not the same as impossibility of change.
3. **Aliasing through functions.** Arguments are references; mutate versus rebind; defensive
   copying; an ownership rule for a function’s parameters.
4. **Copying.** Shallow and deep copy; nested structures; the `copy` module; when a copy is the
   wrong fix.
5. **The Debate: value semantics or reference semantics?** What is settled, what is open, the
   lesson, and the map of positions.

**Opening.** `grid = [[0] * 3] * 3` creates three references to one inner list, so setting one cell
changes a whole column. The behavior is documented and easy to reproduce.

**Feature box.** **The code.** Trace the grid bug through names, objects, and references; fix it
with a comprehension; test the fix with a mutation in each row.

**Debate.** **The Debate: value semantics or reference semantics?** _Settled:_ Python assignment
binds names to objects, and mutation is visible through every alias. _Open:_ how much copying or
immutability a design should impose to make ownership obvious. _The lesson:_ make ownership and
mutation explicit at the function boundary; do not copy defensively without a reason. _The map of
positions:_ reference-first design, value/copy-first design, and immutable-data design, compared on
sharing cost, aliasing risk, and clarity.

**Implications.** Aliasing is not an advanced topic; it explains mutable defaults, shared
configuration, and many “impossible” test failures. A memory diagram is often faster than a
debugger.

**Summary and exercises.** Five bullets: names and objects; identity; mutability; aliasing through
calls; copying. Ten exercises: draw a name-and-object diagram; predict aliasing; repair the grid;
choose shallow or deep copy; explain a mutable default; test a function for input mutation; and
write an ownership note for an interface.

**Further reading.** Python’s data-model reference; the `copy` documentation; a chapter on
references from a programming-languages text; a short essay on value and reference semantics; one
note on garbage collection in CPython.

**Visuals and tables.** `ch25-figure-01` (Figure 4), names and objects; `ch25-figure-02` (Figure 5),
shallow versus deep copy.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapter 24 tested behavior; this chapter explains why some behavior depends
on shared objects rather than values.

**Next-unit hand-off.** Aliasing affects correctness; the size of the data affects cost. Chapter 26
builds the first model of growth and measurement.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 9.5 Chapter 26 — A First Model of Cost

**File:** [`body/06-part/04-chapter-26.md`](body/06-part/04-chapter-26.md)

**Guiding question.** How can you predict that one program will slow down faster than another?

**Provisional claim.** Cost is a function of input size under a stated model; asymptotic growth
predicts scaling, measurements reveal constants, and both are needed.

**Coverage and exclusions.** Counting operations, growth rates, informal Big-O and Big-Theta,
best/worst/average cases, time versus space, benchmarking, profiling, and microbenchmark pitfalls.
Excludes advanced algorithm analysis (Book 04), caches and hardware effects (Book 03), and
production performance engineering (Book 15).

**Planned sections.**

1. **Cost is a function.** Input size, operation count, and the model; why “fast” is an incomplete
   claim.
2. **Growth rates.** Constant, logarithmic, linear, and quadratic; dominant terms; the growth table;
   a first asymptotic vocabulary.
3. **Measuring.** `time.perf_counter`, repetitions, warm-up, variance, and workload; what a
   benchmark can and cannot claim.
4. **Reading a profile.** Find the hot path; optimize the right thing; the cost of premature
   optimization.
5. **The Debate: Big-O or benchmarks?** What is settled, what is open, the lesson, and the map of
   positions.

**Opening.** Finding duplicates with nested loops and with a set produces the same answer; timing
both at 100 and 10,000 items shows a widening gap. The measurement is run in Stage 3 with a stated
environment.

**Feature box.** **The measure.** A benchmark table with hardware, Python version, input sizes,
repetitions, median, and spread. State the workload and the limits of a microbenchmark.

**Debate.** **The Debate: Big-O or benchmarks?** _Settled:_ asymptotic analysis predicts how cost
scales; measurement captures constants, hardware, and implementation effects. _Open:_ which should
drive a beginner’s first optimization decision. _The lesson:_ model first to choose the right
algorithm, then measure to confirm the constant and the actual bottleneck. _The map of positions:_
theory-first, benchmark-first, and profile-first approaches, compared on prediction, effort, and
risk of optimizing the wrong thing.

**Implications.** A program that is fast on ten items can be unusable on a million. The input size
is part of the claim, not an afterthought.

**Summary and exercises.** Five bullets: cost as a function; growth rates; measurement; profiling;
model plus measurement. Ten exercises: count operations; classify growth; time two implementations;
compute a median; read a profile; identify a premature optimization; and design a benchmark for a
file parser.

**Further reading.** Book 04 for algorithms and asymptotic analysis; a chapter on experimental
algorithmics; Python’s `timeit` documentation; a short guide to profiling; one essay on the misuse
of microbenchmarks.

**Visuals and tables.** `ch26-figure-01` (Figure 6), growth curves; Ch. 26, Table 1, “Growth rates
at increasing input sizes,” supported by `data/ch26/`.

**Modules.** Standard computing set; feature box is **The measure.**; debate as above; no omissions.

**Backward connection.** Chapter 25 explained shared objects; this chapter explains why the number
of objects and operations changes the program’s cost.

**Next-unit hand-off.** A program can be correct and fast enough and still be hard to change.
Chapter 27 turns reading and refactoring into a disciplined practice.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 9.6 Chapter 27 — Reading and Refactoring a Program

**File:** [`body/06-part/05-chapter-27.md`](body/06-part/05-chapter-27.md)

**Guiding question.** How do you improve code you did not write without changing what it does?

**Provisional claim.** Refactoring is behavior-preserving change guided by tests and small steps;
reading code is an evidence-gathering skill.

**Coverage and exclusions.** Code reading, naming, duplication, function length, nesting, comments,
a small refactoring catalog, tests as a safety net, code review, and rewrite versus refactor.
Excludes design patterns and team process (Book 11) and large-scale architecture.

**Planned sections.**

1. **Read before you change.** Entry points, data flow, tests, and naming; a reading checklist that
   produces questions, not opinions.
2. **Smells with consequences.** Duplication, long functions, deep nesting, magic values, and mixed
   responsibilities; not style for its own sake.
3. **Refactor in small steps.** Extract function, rename, inline, replace conditional, and move a
   boundary; run tests after each step.
4. **A worked refactor.** A tangled function becomes three tested functions; show the before, the
   diff, and the test run.
5. **The Debate: refactor or rewrite?** What is settled, what is open, the lesson, and the map of
   positions.

**Opening.** A working 60-line function has five responsibilities; the tests pass, but a change to
the output format breaks three callers. The example is constructed for the book and fully
reproducible.

**Feature box.** **The code.** One refactor step at a time with tests; show the diff, the test
result, and the point at which the design became clearer.

**Debate.** **The Debate: refactor or rewrite?** _Settled:_ a rewrite discards accumulated knowledge
and reintroduces old bugs unless the behavior is captured; incremental refactoring preserves
behavior but can be slow. _Open:_ when the structure is so wrong that a rewrite is cheaper, and how
to decide with evidence. _The lesson:_ capture behavior in tests, then change the smallest thing
that improves the design. _The map of positions:_ incremental refactoring, full rewrite, and
strangler-style replacement, compared on risk, cost, and learning.

**Implications.** Reading code is a skill that improves with a checklist. Refactoring is how a
program stays understandable after it works.

**Summary and exercises.** Five bullets: reading for evidence; smells with consequences; small
refactors; tests as a safety net; rewrite trade-offs. Ten exercises: read a function and list its
responsibilities; extract a function; rename a variable; remove duplication; run tests after each
step; review a diff; and decide whether to refactor or rewrite a small module.

**Further reading.** A chapter on refactoring from a software-engineering text; Martin Fowler’s
refactoring catalog as a reference; a guide to code review; one case study of a rewrite that failed;
Book 11 for team-scale practice.

**Visuals and tables.** None. The refactor is shown as a before-and-after code listing, not a
display table.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.

**Backward connection.** Chapters 23–26 supplied design, tests, memory, and cost; this chapter uses
all four to improve existing code.

**Next-unit hand-off.** The capstone is the book’s final integration. Chapter 28 specifies the
reading log that Chapters 29 and 30 build and verify.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 9.7 Part 6 conclusion

**File:** [`body/06-part/06-part-conclusion.md`](body/06-part/06-part-conclusion.md)

**Purpose.** Harvest the part’s claims and give the reader a “you can now” list: specify behavior,
choose tests, reason about aliasing, estimate and measure cost, and refactor with a safety net.
Bridge to the capstone.

**Contents.** Three movements: correctness as evidence; memory and cost as models; refactoring as
disciplined change. End with the capstone brief. No new evidence.

**Word target.** 500 body words, 1 text page.

---

## 10. Part 7 — Capstone

### 10.1 Part framing

**Directory:** [`body/07-part/`](body/07-part/)

**Purpose.** Integrate the book in one small system. The reader specifies a reading log, builds it
in tested increments, and verifies and documents it for another person.

**Chapters:** 28–30.

**Part argument.** A capstone is not a new topic; it is the whole book under one roof. The project
uses strings, collections, functions, modules, files, CSV or JSON, exceptions, tests, memory
reasoning, and a cost decision. Its success is measured by specified behavior, evidence, and
handoff, not by the number of features.

**Part introduction.**
[`body/07-part/00-part-introduction.md`](body/07-part/00-part-introduction.md), 1,000 words. State
the project, the rules of scope, the build order, and the definition of done. Do not preempt the
design chapter.

**Part conclusion.** [`body/07-part/04-part-conclusion.md`](body/07-part/04-part-conclusion.md), 500
words. Close the book: what the reader can now do, what remains in Books 02–04 and the rest of the
series, and how to keep learning. No new evidence.

**Word targets.** Part introduction 1,000 words; Part conclusion 500 words; three chapters at 7,500
words each. Part total 24,000 words.

**Hand-off.** The book ends by naming the next three books and the larger series. There is no
Chapter 31; the final chapter’s closing note has no bridge.

### 10.2 Chapter 28 — Capstone: Requirements and Design

**File:** [`body/07-part/01-chapter-28.md`](body/07-part/01-chapter-28.md)

**Guiding question.** How do you specify a small system before building it?

**Provisional claim.** A capstone is successful when its behavior is specified, its data model is
explicit, and its tests are planned before implementation.

**Coverage and exclusions.** The reading-log brief; user stories; scope; acceptance criteria; data
model; storage format; command-line interface; module boundaries; test plan; milestones. Excludes
graphical interfaces (Book 09), web deployment (Book 10), and multi-user concerns.

**Planned sections.**

1. **The brief.** A personal reading log: add, list, rate, filter, summarize, and persist books.
   State what the program is for and who uses it.
2. **Scope and acceptance criteria.** What is in, what is out, and the examples that define “done”;
   one small feature is deliberately deferred.
3. **Data model and storage.** Record fields, validation, CSV versus JSON, versioning, and the
   failure cases a record can have.
4. **Architecture and test plan.** Modules, interfaces, test cases, and the build order for Chapters
   29–30.
5. **The Debate: plan-driven or iterative?** What is settled, what is open, the lesson, and the map
   of positions.

**Opening.** A paper reading log can answer “what did I read?” but not “which unread books are
highest rated?” The capstone makes the log queryable without inventing a user or a scene.

**Feature box.** **The tradeoff.** Two storage designs, CSV and JSON, and their consequences for
validation, nested ratings, and migration.

**Debate.** **The Debate: plan-driven or iterative development?** _Settled:_ some design before code
prevents rework; feedback during building prevents a beautiful design for the wrong problem. _Open:_
how much design is enough for a small project and when to revise. _The lesson:_ specify the
behavior, sketch the boundaries, then build the smallest end-to-end slice and let tests guide the
next step. _The map of positions:_ plan-driven, iterative/incremental, and evolutionary approaches,
compared on risk, documentation, and change cost.

**Implications.** The capstone’s scope is a promise to the reader. A smaller system that works and
is explained is better than a larger one that is only described.

**Summary and exercises.** Five bullets: the brief; scope; data model; architecture; build order.
Ten exercises: write acceptance criteria; choose a storage format and defend it; design the record;
draw the module graph; write the test plan; and identify one feature to defer.

**Further reading.** A chapter on requirements and acceptance criteria; a short guide to project
scoping; Python’s `csv` and `json` documentation; a case study of a small tool; Book 11 for
team-scale delivery.

**Visuals and tables.** `ch28-figure-01` (Figure 7), the capstone architecture and data flow.

**Modules.** Standard computing set; feature box is **The tradeoff.**; debate as above; no
omissions. The exercises are project tasks rather than fifteen separate questions.

**Backward connection.** Part 6 ended with a tested, refactored program; this chapter turns that
practice into a project brief.

**Next-unit hand-off.** Chapter 29 builds the first vertical slice and grows it under tests.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 10.3 Chapter 29 — Capstone: Implementation

**File:** [`body/07-part/02-chapter-29.md`](body/07-part/02-chapter-29.md)

**Guiding question.** How do you build the capstone incrementally without losing correctness?

**Provisional claim.** Build one vertical slice at a time, keep tests green, and integrate at
boundaries; working software is evidence, but only at the scope tested.

**Coverage and exclusions.** Implementation order, the first vertical slice, adding
filter/rate/summarize, integration at the CLI/service/storage boundaries, error paths, data
validation, version control, and a progress log. Excludes deployment and operations (Book 15).

**Planned sections.**

1. **The first vertical slice.** Add a record, save it, list it; the smallest end-to-end path; what
   “working” means at this stage.
2. **Growing by tests.** Add filter, rate, and summarize; write the test before or with the
   behavior; keep the suite green.
3. **Integrating the boundaries.** CLI parsing, service rules, storage, and error reporting; test
   each boundary and one full path.
4. **When the design meets reality.** Revise the plan, record decisions, resist scope creep, and
   keep a short change log.
5. **The Debate: generality or the simplest thing?** What is settled, what is open, the lesson, and
   the map of positions.

**Opening.** The first slice runs end to end in about 40 lines. It is ugly but testable; the chapter
uses it to show why a vertical slice beats a pile of unfinished modules.

**Feature box.** **The code.** Walk the first slice and its tests: one record, one file write, one
list command, one assertion. Show the failure when the file is missing.

**Debate.** **The Debate: generality or the simplest thing that works?** _Settled:_ abstraction has
a cost and should be paid when variation appears; a general solution built before the second use
case often guesses wrong. _Open:_ when a small abstraction is cheaper than duplicating a third time.
_The lesson:_ build the simplest slice, notice the variation, then extract the abstraction with
tests in place. _The map of positions:_ YAGNI, abstraction-first, and the rule of three, compared on
rework, duplication, and design clarity.

**Implications.** A working slice is evidence that the boundaries connect. A folder of perfect
modules that has never run together is not.

**Summary and exercises.** Five bullets: vertical slice; tests; boundary integration; design
revision; scope control. Ten exercises: build the first slice; add one command; write an integration
test; handle a missing file; record a design change; and review the diff.

**Further reading.** A chapter on incremental delivery; a guide to version control for small
projects; the `argparse` documentation; a short essay on YAGNI; Book 11 for team workflow.

**Visuals and tables.** None. The slice is a code listing and a test run; the architecture remains
Figure 7.

**Modules.** Standard computing set; feature box is **The code.**; debate as above; no omissions.
The exercises are project tasks rather than fifteen separate questions.

**Backward connection.** Chapter 28 specified the system; this chapter builds it in the smallest
testable increments.

**Next-unit hand-off.** A working program is not yet a finished one. Chapter 30 verifies it against
the brief and prepares the handoff.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 10.4 Chapter 30 — Capstone: Verification, Documentation, and Handoff

**File:** [`body/07-part/03-chapter-30.md`](body/07-part/03-chapter-30.md)

**Guiding question.** What makes a small program finished enough to hand to someone else?

**Provisional claim.** A program is finished when its behavior is verified, its limits are
documented, and another person can run it without the author present.

**Coverage and exclusions.** Acceptance testing, the regression suite, README, installation, usage,
data format, limitations, code cleanup, demo, retrospective, and the series bridge. Excludes release
engineering (Book 15), legal review (Book 17), and production operations.

**Planned sections.**

1. **Acceptance against the brief.** Run every criterion; record failures; fix or re-scope;
   distinguish a defect from a missing feature.
2. **The regression suite.** Organize tests, run from a clean environment, remove nondeterminism,
   and record the command and result.
3. **Documentation for a stranger.** README, install, usage, data format, limits, troubleshooting; a
   checklist a new reader can follow.
4. **Handoff and reflection.** Demo, code tour, known issues, what to learn next, and the bridge to
   Books 02–04 and the series.
5. **The Debate: tests, documentation, or operations as the definition of done?** What is settled,
   what is open, the lesson, and the map of positions.

**Opening.** A fresh checkout fails because the README omits the data-file path. The failure is a
handoff defect, not a code defect; the chapter fixes it and reruns the instructions.

**Feature box.** **The tradeoff.** What belongs in the README and what belongs in code comments; a
short documentation checklist for a small program.

**Debate.** **The Debate: what counts as done?** _Settled:_ a program that cannot be run,
understood, or trusted by another person is not finished, however many tests pass. _Open:_ how much
documentation and operational detail a small project needs, and who owns the definition. _The
lesson:_ define done in terms of evidence and handoff, then check each item. _The map of positions:_
test-driven done, documentation-driven done, and operational done, compared on confidence,
maintainability, and cost.

**Implications.** The capstone ends with a program another person can run and a reader who can
explain why it works. That is the book’s definition of fluency.

**Summary and exercises.** Five bullets: acceptance; regression; documentation; handoff; definition
of done. Ten exercises: run the acceptance checklist; write a README; reproduce a clean install;
record a known limitation; give a five-minute demo; and write a retrospective.

**Further reading.** A guide to writing READMEs; a chapter on acceptance testing; the Python
packaging and `venv` documentation; a short essay on maintainability; Book 02, Book 03, and Book 04
for the next steps.

**Visuals and tables.** None. The acceptance checklist is prose and a list; Figure 7 remains the
architecture reference.

**Modules.** Standard computing set; feature box is **The tradeoff.**; debate as above; no
omissions. The final chapter has a closing note and no bridge to a Chapter 31; the series handoff
replaces the bridge.

**Backward connection.** Chapter 29 produced a working slice; this chapter verifies it, documents
it, and closes the book.

**Next-unit hand-off.** None within this book. The closing note hands the reader to Book 02,
_Discrete Mathematics_; Book 03, _Computer Organization and Architecture_; and Book 04, _Algorithms
and Data Structures_, and names the rest of the series.

**Word target.** 7,500 body words, 15 text pages. Draft to about 7,700 words.

### 10.5 Part 7 conclusion

**File:** [`body/07-part/04-part-conclusion.md`](body/07-part/04-part-conclusion.md)

**Purpose.** Close the book. Harvest the capstone’s claims, give the reader a final “you can now”
list, and hand off to Books 02–04 and the series. No new evidence and no prediction about the future
of computing.

**Contents.** Three movements: what the capstone demonstrated; what the reader can now do; where to
go next in the series. End with the book’s thesis restated as a practice, not a slogan.

**Word target.** 500 body words, 1 text page.

---

## 11. Appendices

### 11.1 Appendix A — Python Language and Standard Library Reference

**File:** [`back/00-appendix-a.md`](back/00-appendix-a.md)

**Purpose.** A compact reference to the Python constructs and standard-library tools used in the
book. It is a lookup aid, not a tutorial; each entry points back to the chapter that teaches the
construct.

**Contents.**

1. **A.1 Syntax and statement summary.** A table of the statements and expression forms used in the
   book, with one example each and a pointer to the owning chapter. App. A, Table 1.
2. **A.2 Built-in functions.** A table of the built-ins used in the book, split into two panels if
   it exceeds the 24-row cap: conversion and inspection; iteration and aggregation. The entries are
   `abs`, `all`, `any`, `bool`, `dict`, `enumerate`, `float`, `hash`, `input`, `int`, `isinstance`,
   `iter`, `len`, `list`, `max`, `min`, `next`, `open`, `print`, `range`, `repr`, `reversed`,
   `round`, `set`, `sorted`, `str`, `sum`, `tuple`, `type`, and `zip`. App. A, Table 2.
3. **A.3 Collection operations and costs.** A table of the common list, tuple, dictionary, and set
   operations, their forms, and their stated cost under the book’s model. App. A, Table 3.
4. **A.4 Error catalog.** A table of the exceptions and error messages a beginner meets most often,
   with the usual cause and the first check. App. A, Table 4.

**Data dependency.** `data/app-a/`, with one contract covering App. A, Tables 1–4. Every printed
cell is verified against the Python 3.12+ language reference, library reference, or a reproduced
CPython session. Error messages are quoted from a named CPython version; a message that changes
across versions is marked with the versions tested.

**Source basis.** Python language reference, built-in types reference, library reference, and the
`dis`, `unittest`, `csv`, `json`, and `pathlib` documentation. PEPs are cited by number where they
define a behavior. No third-party reference is used for a normative claim.

**Visuals.** None.

**Word target.** 10,000 body words, 20 text pages. **Sizing key:** `tables:20`. Dense tables are
budgeted by rows and a layout proof, not only by the word count.

**Scope note.** The Stage 0 scaffold called this appendix “Language and Tooling Reference.” Stage 1
narrows it to language and standard-library reference and moves installation, virtual environments,
and tooling to Appendix B. The scaffold is replaced in Stage 2; this is a planned scope change, not
a second appendix.

### 11.2 Appendix B — Command-Line, Environment, and Tooling Guide

**File:** [`back/01-appendix-b.md`](back/01-appendix-b.md)

**Purpose.** A tested guide to running Python and the book’s examples on a reader’s own machine. It
covers the environment once so the chapters can assume it.

**Contents.**

1. **B.1 Install and check Python.** Supported versions, the `python3` and `py` launchers, version
   checks, and what to do when the wrong interpreter starts.
2. **B.2 Terminal basics.** Working directory, paths, listing files, creating directories, and
   quoting paths with spaces; POSIX commands with Windows equivalents.
3. **B.3 Virtual environments and packages.** `venv`, activation, `pip`, `requirements.txt`, and
   when the book does not need a third-party package.
4. **B.4 Editors, the REPL, and scripts.** A minimal editor workflow, running a file, passing
   arguments, and reading the exit status.
5. **B.5 Running the tests.** The standard-library `unittest` command, the expected output, and a
   clean-environment check.
6. **B.6 Troubleshooting.** Wrong interpreter, module not found, permission denied, encoding error,
   and a stale `__pycache__`; each with a first check.
7. **B.7 Project checklist.** A short list for starting, running, testing, and handing off a small
   project.

**Data dependency.** None. Commands appear as tested code listings, not display tables.

**Source basis.** Python documentation for `venv`, `pip`, and the command line; the operating-system
documentation for the named commands. Every command is tested on the platforms named beside it at
the cutoff.

**Visuals.** None.

**Word target.** 6,000 body words, 12 text pages. **Sizing key:** `methodology:12`.

### 11.3 Appendix C — Exercise Answers

**File:** [`back/02-appendix-c.md`](back/02-appendix-c.md)

**Purpose.** Worked answers to every chapter’s exercises, so a self-study reader can check reasoning
and code without an instructor.

**Contents.** Thirty chapter sections, each headed `Ch. N — Chapter Title`, with answers numbered
`Ch. N, Exercise M`. Each answer states the expected result or the reasoning, gives tested code
where code is the answer, and names the environment for any listing. Open-ended exercises receive a
sample response or a rubric, not a single “correct” answer. Answers that depend on a measurement
report the hardware, Python version, input size, and repetitions.

**Policy.**

- **Where answers live.** A separate appendix, not the end of each chapter.
- **Who sees them.** Every reader; there is no instructor-only material in the EPUB.
- **What an answer is.** A worked solution for a routine exercise, a sample response or rubric for
  an open exercise, and tested code for an implementation exercise. The kind is labeled.
- **How they are numbered.** By chapter and exercise, matching the exercise numbering exactly.
- **Who checks them.** Every answer is solved independently and every code answer is run in the
  stated environment before release.
- **Rights.** Author-written; no publisher’s instructor manual is reproduced.

**Data dependency.** None. Code listings are excluded from the body-word count but occupy page
space; the page allowance includes them.

**Visuals.** None.

**Word target.** 30,000 body words, 60 text pages, plus code listings. **Sizing key:**
`exercises:60`. If the answers exceed the allowance, split the appendix by part or shorten sample
responses; do not drop an answer or publish an untested one.

---

## 12. Named back matter

### 12.1 Glossary

**File:** [`back/03-glossary.md`](back/03-glossary.md)

**Purpose.** Define the terms this book owns or uses in a specialized way, with a pointer to the
chapter that first defines each term.

**Contents.** Roughly 120 terms, alphabetical, one to three sentences each. The entries distinguish
easily confused pairs: value and object; name and binding; parameter and argument; expression and
statement; iterable and iterator; mutable and immutable; alias and copy; exception, error, and bug;
test and proof; cost model and benchmark. Each entry links to the owning chapter heading or anchor;
there are no page numbers.

**Word target.** 3,000 body words, 6 text pages. **Sizing key:** `glossary`. The glossary is named
back matter, not an appendix.

### 12.2 Further reading

**File:** [`back/04-further-reading.md`](back/04-further-reading.md)

**Purpose.** A selective, annotated guide to the next works a reader should consult after this book.

**Contents.** Four tiers: beginner courses and books; Python documentation and specifications;
computing foundations; and practice and projects. Each entry gives the edition or version, two
sentences on its value, and one sentence on its limits. The guide includes Python’s tutorial and
language reference, a discrete-mathematics text for Book 02, a computer-architecture text for Book
03, an algorithms text for Book 04, and a small number of general books on programming practice. It
chooses **further reading** as the book’s one works-list form; there is no separate bibliography or
references file.

**Word target.** 3,000 body words, 6 text pages. **Sizing key:** `further-reading`.

---

## 13. Visual register

The full register is [`visuals.md`](visuals.md). The table below is the plan’s promise list; every
ID here has a register row with the same ID, asset path, caption, alt text, rights basis, and
status.

| ID               | Display  | Type    | Owner      | Claim                                                                                                               | Status  |
| ---------------- | -------- | ------- | ---------- | ------------------------------------------------------------------------------------------------------------------- | ------- |
| `ch02-figure-01` | Figure 1 | diagram | Ch. 2, §3  | A Python program passes through source, bytecode, and interpreter states, and each stage has its own failure modes. | planned |
| `ch11-figure-01` | Figure 2 | diagram | Ch. 11, §2 | Each call creates a frame with its own local names; the stack explains scope, tracebacks, and recursion.            | planned |
| `ch18-figure-01` | Figure 3 | diagram | Ch. 18, §3 | Imports form a directed graph; package boundaries and import direction determine initialization order and coupling. | planned |
| `ch25-figure-01` | Figure 4 | diagram | Ch. 25, §1 | Assignment binds a name to an object; two names can refer to the same mutable object.                               | planned |
| `ch25-figure-02` | Figure 5 | diagram | Ch. 25, §4 | A shallow copy shares nested objects; a deep copy duplicates them, and the difference changes mutation behavior.    | planned |
| `ch26-figure-01` | Figure 6 | chart   | Ch. 26, §2 | As input size grows, the dominant term determines cost; constants matter mainly at small sizes.                     | planned |
| `ch28-figure-01` | Figure 7 | diagram | Ch. 28, §4 | The reading log separates the command line, domain logic, and storage so each boundary can be tested independently. | planned |

**Production notes.** All seven are original diagrams or charts produced with deterministic tools.
No third-party image, screenshot, or generated illustration is planned. Editable masters go in
`images/source/`; publication assets go in `images/figures/` as `figure-01.png` through
`figure-07.png`. Each asset is 1,600 pixels wide or wider, grayscale-safe, 300 PPI, and tested at
3.5 inches. Captions, source lines, and alt text live in HTML, not in the image.

**Shared use.** No figure is shared across owners at Stage 1. If a later chapter reuses Figure 1,
the register records the second use and the number does not change.

**Status.** All seven are `planned` at Stage 1. Stage 6 produces and verifies them; a visual that
cannot pass the six-question test is removed from the promise rather than shipped as decoration.

---

## 14. Data register

Every display table has an owner, a claim, and a data record. The records are created in Stage 5;
the paths below are planned and are shown in code font until the directories exist.

| Table                                                        | Owner        | Claim                                                                                 | Data record   | Status  |
| ------------------------------------------------------------ | ------------ | ------------------------------------------------------------------------------------- | ------------- | ------- |
| **Ch. 3, Table 1** — Python’s core scalar types              | Ch. 3, §1    | The type of a value determines which operations are valid and how results behave.     | `data/ch03/`  | planned |
| **Ch. 4, Table 1** — Operator precedence and associativity   | Ch. 4, §2    | Evaluation order follows precedence and associativity, and parentheses override both. | `data/ch04/`  | planned |
| **Ch. 17, Table 1** — Choosing a collection from operations  | Ch. 17, §1   | The operations a program needs determine which built-in collection is appropriate.    | `data/ch17/`  | planned |
| **Ch. 21, Table 1** — CSV, JSON, and configuration compared  | Ch. 21, §1   | The three formats preserve different structures and carry different validation risks. | `data/ch21/`  | planned |
| **Ch. 26, Table 1** — Growth rates at increasing input sizes | Ch. 26, §2   | Growth rate, not a single timing, predicts how cost changes with input size.          | `data/ch26/`  | planned |
| **App. A, Table 1** — Syntax and statement summary           | App. A, §A.1 | The book’s Python constructs have stable forms and can be looked up by name.          | `data/app-a/` | planned |
| **App. A, Table 2** — Built-in functions                     | App. A, §A.2 | The built-ins used in the book have defined inputs, outputs, and failure modes.       | `data/app-a/` | planned |
| **App. A, Table 3** — Collection operations and costs        | App. A, §A.3 | Collection operations differ in form and in stated cost under the book’s model.       | `data/app-a/` | planned |
| **App. A, Table 4** — Error catalog                          | App. A, §A.4 | Common exceptions have characteristic causes and first checks.                        | `data/app-a/` | planned |

**Table contract rules.** Each data record has a README, a frozen contract, a ledger, a cell file
per table, a checks record, and an exceptions record. Every printed cell, including every leading
row label, is verified against an exact locator or is explicitly `n/a` or `not_applicable`. Source
keys resolve to the owning manuscript unit’s combined notes. No table is an image. Each table has at
most four columns and 24 rows; a larger matrix is split into lettered panels and tested at the
smallest supported font size.

**No duplication.** Appendix A owns the consolidated collection-operation and cost table. Chapter 17
owns the choice table, which compares collections by required operations. A chapter that needs a
cost figure cites App. A, Table 3 rather than reprinting it. Chapter 3 and Chapter 4 own their
scalar-type and precedence tables because those tables are part of the teaching argument, not
reference duplication.

**Status.** All nine tables are `planned`. The printed table status moves to `data-ready`,
`drafted`, and `verified` in Stages 5, 7, and 8. A table is not `drafted` while a printed cell is
unverified.

---

## 15. Length and budget

### 15.1 Measure

**Measure:** 500 words per text page, the project’s calibrated planning measure for a 10.5–11 pt
serif on US Letter with the PDF stylesheet. Body words are prose, headings, table cells, table
captions, and table source and notes lines; image captions, alt text, note definitions, link
destinations, and fenced or inline code are excluded. Text pages are `ceil(body words ÷ 500)` line
by line, plus the fixed front/back allowance. Notes, images, and code are outside the text-page
count and are measured in the PDF proof at release.

### 15.2 Estimator assumptions

```bash
python3 tools/estimate_book.py --chapters 30 --parts 7 --chapter-pages 15 \
  --appendices tables:20,methodology:12,exercises:60 \
  --back-matter glossary,further-reading --markdown
```

The plan is 30 chapters in 7 parts. Each chapter is budgeted at 15 text pages (7,500 words), the
lower half of the calibrated 7,100–10,800-word prediction interval, to keep a 30-chapter
introductory book readable. Each part has a 1,000-word introduction and a 500-word conclusion. The
Introduction is 10,000 words. Appendix A is a 20-page table reference; Appendix B is a 12-page
methodology guide; Appendix C is a 60-page answer key. Named back matter is a 6-page glossary and a
6-page further-reading guide.

### 15.3 Budget table

| Component          |       Words | Text pages | Notes                                           |
| ------------------ | ----------: | ---------: | ----------------------------------------------- |
| Introduction       |      10,000 |         20 | Sizing estimate.                                |
| Part introductions |       7,000 |         14 | 7 parts × 2 pages.                              |
| Part conclusions   |       3,500 |          7 | 7 parts × 1 page.                               |
| Chapters           |     225,000 |        450 | 30 chapters × 15 pages.                         |
| Appendices         |      46,000 |         92 | tables (20), methodology (12), exercises (60).  |
| Back matter        |       6,000 |         12 | glossary (6), further-reading (6).              |
| Front/back matter  |           — |         10 | Fixed allowance; generated pages.               |
| **Total**          | **297,500** |    **605** | Text pages exclude notes, images, and captions. |

### 15.4 Reconciliation

The total is 297,500 body words and 605 text pages. The chapter allowance is 30 × 7,500 = 225,000
words; part framing is 7 × 1,000 + 7 × 500 = 10,500 words; the Introduction is 10,000; appendices
are 10,000 + 6,000 + 30,000 = 46,000; named back matter is 6,000. The page total is the sum of the
rounded lines plus 10 generated front/back pages. The estimate is a planning allowance, not a
measured PDF page count.

The chapter target is 7,500 words, but the calibrated fixed-target finding is that actual output
lands at about 0.971 of a target. Drafting to about 7,700 words per chapter should land near the
7,500-word allowance. The target is not a quota: if a chapter needs more space, reallocate from a
neighboring chapter or split the chapter; do not pad or cut evidence to hit it.

### 15.5 Budget risks

- **Answer-key growth.** Appendix C is the largest single allowance. If 300 answers plus tested code
  exceed 60 pages, split the appendix by part or shorten sample responses; do not drop answers or
  publish untested code.
- **Chapter drift.** If chapters land near the 9,000-word mean instead of 7,500, the book grows by
  about 45,000 words and 90 pages. Record the drift and reconcile the plan; do not hide it by
  shrinking the answer key.
- **Table production.** Appendix A may need more space if the error catalog or collection tables
  grow. Split a table into panels or move detail into prose; do not shrink the type below body size.
- **Code space.** Code listings are excluded from body words but occupy pages. The PDF proof
  measures them separately; the 605-page allowance does not include them.
- **Notes.** Notes scale with claims, not pages. They are outside the text-page count and are
  measured in the proof.

---

## 16. Conventions and decisions

### 16.1 Language, version, and environment

- **Python.** Python 3.12 or later; CPython is the reference implementation unless a passage names
  another. Every runnable listing states the interpreter version and any dependency.
- **Command line.** `python3` on POSIX and `py` on Windows; the difference is explained in Appendix
  B and repeated where a command is platform-specific.
- **Encoding and newlines.** UTF-8 source and data files; LF in the repository; text files opened
  with an explicit encoding; newline behavior stated when it matters.
- **Style.** Four-space indentation, 88-column soft limit, one statement per line, and names that
  state purpose. The book teaches readable code without enforcing a formatter.
- **Dependencies.** Core examples use the standard library. `unittest` is the test runner; `pytest`
  is mentioned as an alternative in Chapter 12 and the further reading, not required for an
  exercise.
- **Type hints.** Introduced in Chapter 10 as optional documentation. They are not required in every
  listing and are not used to hide a runtime check.

### 16.2 Code and evidence

- **Runnable listings.** Every listing presented as runnable is run in the stated environment.
  Output is shown separately from source; prompts and shell commands are marked.
- **Pseudocode.** Labeled as pseudocode; its assignment, equality, indexing, and control-flow
  conventions are stated.
- **Errors.** Error messages are quoted from a named CPython version. A message that differs across
  versions is marked with the versions tested.
- **Tests.** A passing test suite is evidence, not proof. Coverage is reported as a diagnostic, not
  a certificate.
- **Measurements.** Hardware, operating system, Python version, workload, input size, repetitions,
  and a measure of spread. A microbenchmark is labeled as one.
- **Code provenance.** Code is written for the book unless a listing cites a repository, commit,
  path, and license. AI-assisted code, if any, is tested, disclosed, and never treated as evidence.
- **Security and privacy.** No secrets, personal data, or identifying logs in examples. Failure
  examples use synthetic data.

### 16.3 Terms and typography

- **Terms defined at first use.** Program, source code, bytecode, interpreter, value, object, name,
  binding, type, expression, statement, function, parameter, argument, return value, scope, frame,
  call stack, collection, iterable, iterator, exception, test, alias, mutability, and cost model.
- **Distinctions preserved.** Program versus process; language versus implementation; parameter
  versus argument; expression versus statement; iterable versus iterator; equality versus identity;
  mutable versus immutable; exception versus error; test versus proof.
- **Voice.** Present tense for how a program or language behaves; past tense for history and for
  what a specification said. No anthropomorphism; a program does not want or understand.
- **No “simply” or “just.”** A step that is simple for the author may be the chapter’s hard problem.
- **Typography.** Curly quotation marks and apostrophes; spaced em dashes; en dashes for ranges;
  three periods for an ellipsis; code in backticks or fenced blocks; bold labels only for the named
  module leads.
- **Numbers and units.** SI units; decimal and binary storage units distinguished; percentages with
  a denominator; benchmark values with a unit and a spread.

### 16.4 Exercises and answer key

- **Count and grade.** Ten exercises per chapter, graded from routine to open-ended. Each chapter
  includes an implementation task, a debugging task, an analysis task, and a test-design task.
- **Numbering.** `Ch. N, Exercise M` in both the chapter and Appendix C. An answer key that requires
  a second lookup is a defect.
- **Answers.** Appendix C contains every answer. Routine answers are worked solutions;
  implementation answers include tested code; open answers include a sample response or a rubric.
- **Independence.** Every answer is solved and checked by someone other than the person who wrote
  the exercise where possible; every code answer is run in the stated environment.
- **No instructor-only promise.** The EPUB contains the answers; there is no hidden supplement that
  the reader is told to request.

### 16.5 Notes and citations

- **One combined list per unit.** No separate `## Sources`, `## References`, or bibliography heading
  inside a chapter or appendix.
- **Keys.** `intro-`, `partNN-`, `chNN-`, `app-a-`, `app-b-`, `app-c-`, `glossary-`, and
  `further-reading-`. Descriptive, stable, and never numeric.
- **Citations.** Python documentation by section title and version; PEPs by number and title;
  CPython source by repository, commit, path, and line range; books by edition and page. Access
  dates are recorded for web sources.
- **Quotations.** Transcribed from the identified edition or version; short excerpts only;
  attribution and license noted.
- **Editorial notes.** Open questions and planned checks use a named editorial note in the same
  combined list, not a separate file.

### 16.6 Visual and table conventions

- **Figures.** Book-wide numbering, one owner, one register row, caption and alt text in HTML,
  3.5-inch grayscale test, and a deterministic master. No screenshot of code or of a table.
- **Tables.** Numbered within the owning unit (`Ch. 3, Table 1`; `App. A, Table 1`). Four columns
  and 24 rows maximum; bold leading cell; caption, source line, and notes; HTML, never an image;
  tested at the smallest supported font size.
- **Data.** Every display table has a data record under `data/<owner>/` and passes
  `make check-data BOOK=book01` before it is called drafted.
- **Rights.** Original diagrams and code are author-owned. Quoted documentation is short and
  attributed. No third-party image is planned.

### 16.7 Cross-references and series integration

- **Book and chapter references.** “Book 04, Chapter 6” rather than a bare title. The reference
  names the unit that owns the definition.
- **No duplication.** This book defines the entry-level terms; later books own algorithms,
  architecture, operating systems, databases, and web construction. A later concept is summarized
  only as far as this book needs it, then handed off.
- **Bridges.** Each chapter’s closing note names the next chapter’s opening. Part conclusions bridge
  to the next part. Chapter 30 closes the book and hands off to Books 02–04.
- **Series table.** The root [`README.md`](../README.md) lists the book and its position; this
  book’s [`README.md`](README.md) records the Stage 1 plan and the build commands.

### 16.8 Open decisions and risks

| Item                                   | Decision or risk                                                                  | Owner  | Next action                                                                         |
| -------------------------------------- | --------------------------------------------------------------------------------- | ------ | ----------------------------------------------------------------------------------- |
| **Python version at drafting**         | Examples target 3.12+; by December 2026 a newer 3.x may be current.               | Author | Record the exact interpreter version beside every listing; note behavior changes.   |
| **Answer-key length**                  | 60 pages is an estimate for 300 answers plus code.                                | Author | Measure the drafted appendix; split by part if it exceeds the allowance.            |
| **Data verification**                  | Nine tables, six data records; Appendix A is the largest verification job.        | Author | Create the contracts in Stage 5; verify every cell against the named documentation. |
| **Visual production**                  | Seven original figures, all `planned`.                                            | Author | Draw, caption, and test at 3.5 inches in Stage 6.                                   |
| **Capstone scope**                     | The reading log is deliberately small; a larger project would break the schedule. | Author | Keep the acceptance criteria in Chapter 28; defer features rather than expand.      |
| **Cover**                              | No cover asset exists.                                                            | Author | Add `images/cover.jpg` before release; the KDP EPUB omits it.                       |
| **Rights**                             | Metadata uses the series copyright line.                                          | Author | Confirm the rights basis before release.                                            |
| **No preface; no epigraphs; no index** | Deliberate omissions recorded in §1.6 and this table.                             | Author | Do not add them late without updating the budget and the module plan.               |

---

## 17. Manuscript manifest

### 17.1 Manifest

Every file below has an outline entry, a status row, and a note prefix. Paths are relative to
`book01/`. Stage 1 status is `planned` unless the file is an existing Stage 0 scaffold, which is
marked `seeded`.

| File                                   | Unit                | Stage 1 status      |
| -------------------------------------- | ------------------- | ------------------- |
| `front/00-introduction.md`             | Introduction        | `seeded` (scaffold) |
| `body/01-part/00-part-introduction.md` | Part 1 introduction | `planned`           |
| `body/01-part/01-chapter-1.md`         | Chapter 1           | `planned`           |
| `body/01-part/02-chapter-2.md`         | Chapter 2           | `planned`           |
| `body/01-part/03-chapter-3.md`         | Chapter 3           | `planned`           |
| `body/01-part/04-chapter-4.md`         | Chapter 4           | `planned`           |
| `body/01-part/05-part-conclusion.md`   | Part 1 conclusion   | `planned`           |
| `body/02-part/00-part-introduction.md` | Part 2 introduction | `planned`           |
| `body/02-part/01-chapter-5.md`         | Chapter 5           | `planned`           |
| `body/02-part/02-chapter-6.md`         | Chapter 6           | `planned`           |
| `body/02-part/03-chapter-7.md`         | Chapter 7           | `planned`           |
| `body/02-part/04-chapter-8.md`         | Chapter 8           | `planned`           |
| `body/02-part/05-part-conclusion.md`   | Part 2 conclusion   | `planned`           |
| `body/03-part/00-part-introduction.md` | Part 3 introduction | `planned`           |
| `body/03-part/01-chapter-9.md`         | Chapter 9           | `planned`           |
| `body/03-part/02-chapter-10.md`        | Chapter 10          | `planned`           |
| `body/03-part/03-chapter-11.md`        | Chapter 11          | `planned`           |
| `body/03-part/04-chapter-12.md`        | Chapter 12          | `planned`           |
| `body/03-part/05-part-conclusion.md`   | Part 3 conclusion   | `planned`           |
| `body/04-part/00-part-introduction.md` | Part 4 introduction | `planned`           |
| `body/04-part/01-chapter-13.md`        | Chapter 13          | `planned`           |
| `body/04-part/02-chapter-14.md`        | Chapter 14          | `planned`           |
| `body/04-part/03-chapter-15.md`        | Chapter 15          | `planned`           |
| `body/04-part/04-chapter-16.md`        | Chapter 16          | `planned`           |
| `body/04-part/05-chapter-17.md`        | Chapter 17          | `planned`           |
| `body/04-part/06-part-conclusion.md`   | Part 4 conclusion   | `planned`           |
| `body/05-part/00-part-introduction.md` | Part 5 introduction | `planned`           |
| `body/05-part/01-chapter-18.md`        | Chapter 18          | `planned`           |
| `body/05-part/02-chapter-19.md`        | Chapter 19          | `planned`           |
| `body/05-part/03-chapter-20.md`        | Chapter 20          | `planned`           |
| `body/05-part/04-chapter-21.md`        | Chapter 21          | `planned`           |
| `body/05-part/05-chapter-22.md`        | Chapter 22          | `planned`           |
| `body/05-part/06-part-conclusion.md`   | Part 5 conclusion   | `planned`           |
| `body/06-part/00-part-introduction.md` | Part 6 introduction | `planned`           |
| `body/06-part/01-chapter-23.md`        | Chapter 23          | `planned`           |
| `body/06-part/02-chapter-24.md`        | Chapter 24          | `planned`           |
| `body/06-part/03-chapter-25.md`        | Chapter 25          | `planned`           |
| `body/06-part/04-chapter-26.md`        | Chapter 26          | `planned`           |
| `body/06-part/05-chapter-27.md`        | Chapter 27          | `planned`           |
| `body/06-part/06-part-conclusion.md`   | Part 6 conclusion   | `planned`           |
| `body/07-part/00-part-introduction.md` | Part 7 introduction | `planned`           |
| `body/07-part/01-chapter-28.md`        | Chapter 28          | `planned`           |
| `body/07-part/02-chapter-29.md`        | Chapter 29          | `planned`           |
| `body/07-part/03-chapter-30.md`        | Chapter 30          | `planned`           |
| `body/07-part/04-part-conclusion.md`   | Part 7 conclusion   | `planned`           |
| `back/00-appendix-a.md`                | Appendix A          | `seeded` (scaffold) |
| `back/01-appendix-b.md`                | Appendix B          | `planned`           |
| `back/02-appendix-c.md`                | Appendix C          | `planned`           |
| `back/03-glossary.md`                  | Glossary            | `planned`           |
| `back/04-further-reading.md`           | Further reading     | `planned`           |

### 17.2 Stage 0 scaffold retirement

The Stage 0 scaffold [`body/01-part/00-chapter-1.md`](body/01-part/00-chapter-1.md) is a placeholder
for Chapter 1. Stage 2 replaces it with
[`body/01-part/01-chapter-1.md`](body/01-part/01-chapter-1.md) and removes the scaffold. The
scaffold is not part of the planned manifest; it exists only because Stage 0 needed a buildable
structure.

The Stage 0 Introduction and Appendix A scaffolds remain at their planned paths but are replaced in
Stage 2. No file is renamed to repair a citation; the only rename is this planned scaffold
retirement, recorded here and in [`status.md`](status.md).

### 17.3 Correspondence summary

- **Outline entries.** Every planned manuscript file has a named entry in §§3–12 and a row in §17.1.
- **Status.** Every file has a row in [`status.md`](status.md) with `planned` or `seeded` and its
  blocker.
- **Note prefixes.** Introduction `intro-`; Part 1 `part01-` through Part 7 `part07-`; Chapter 1
  `ch01-` through Chapter 30 `ch30-`; Appendix A `app-a-`, Appendix B `app-b-`, Appendix C `app-c-`;
  Glossary `glossary-`; Further reading `further-reading-`.
- **Visuals.** All seven promised IDs appear in both §13 and [`visuals.md`](visuals.md).
- **Data.** All nine display tables appear in §14 with a data owner and a status.
- **Budget.** Every file maps to one budget row: Introduction, Part introductions, Part conclusions,
  Chapters, Appendices, or Back matter. No file is double-counted.

---
