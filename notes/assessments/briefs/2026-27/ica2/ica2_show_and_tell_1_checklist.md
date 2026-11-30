---
title: "ICA2 - Show and Tell 1 Checklist"
module-code: COMP C8Z03
module-title: Object-Oriented Programming
programme: "BSc (Hons) in Computing in Games Development; BSc (Hons) in Computing in Software Development"
stage: 2
institution: DkIT
author: OOP Teaching Team
academic-year: 2026/27
last-updated: 2026-11-30
doc-type: assessment-guide
related-brief: 2026-27-l8-s1-oop-ica2.md
---

# ICA2 - Show and Tell 1 Checklist

Show and tell 1 is in the **second lab of Semester 3, Week 12**. You get a 5-minute slot to run your code, talk through your `PROGRESS.md` entry, and get feedback before the Christmas break.

Show and tell 1 is **not graded**. This checklist tells you what we expect to see, so that you know you are on track and know what to do over the break. We expect most of you to have spent about 6 to 12 hours on the project by then.

> [!IMPORTANT]
> The show and tell is not graded, but attending it, with a `PROGRESS.md` entry and the tag `st1` pushed, is a **must-have** (brief, section 10). If you miss it without an excused absence, your project is not graded.

## How to use this checklist

The checklist has three levels. Work through them in order.

| Level | What it means |
|:--|:--|
| **A. Must have** | Everyone should have all of this. If something here is missing, it is the first thing to fix. |
| **B. Should have** | Most of you should have most of this. Anything not done goes into the **Next** heading of your `PROGRESS.md`. |
| **C. If you are ahead** | Only start this when A and B are done. Do not start the help desk class before your ticket classes work. |

The task numbers, such as **Task 5**, are the numbered requirements in the brief.

## A. Must have

### A1. Repository and set-up

| Item | Brief | Done |
|:--|:--|:--:|
| Private GitHub repository named `L8-Y2-OOP-ICA2-STUDENT_NAME` | Section 10 | [ ] |
| Lecturer (`nmcguinness`) added as a collaborator, and the repository link on Moodle | Section 10 | [ ] |
| AI features in IntelliJ turned off | Section 11 | [ ] |
| The three given interfaces are in the package `ica2.api`, with nothing changed or deleted | Section 3.2 | [ ] |
| The project compiles from a fresh clone | Section 10 | [ ] |
| At least 6 commits so far, each with a clear message that follows the commit message guidelines | Section 8 | [ ] |
| Tag `st1` pushed **before** your lab, and checked on GitHub. The [setup guide, Part 7](ica2_github_setup.md#part-7---push-a-show-and-tell-tag) shows how. | Section 10 | [ ] |

### A2. Enums and `Ticket`

| Item | Brief | Done |
|:--|:--|:--:|
| `Priority` and `Status` enums, with the values in the order given | Section 4.2 | [ ] |
| `Ticket` is `public sealed abstract`, with every field `private` and the id `final` | Tasks 1, 2 | [ ] |
| `Ticket` can give the six things the help desk needs: id, priority, status, posting date, tags and agent | Section 4.1 | [ ] |
| The constructor rejects bad arguments with an `IllegalArgumentException` that names the field and the bad value | Task 3 | [ ] |
| `getTags()` does not hand out the ticket's own set | Task 4 | [ ] |
| `equals` and `hashCode` use the id, are `final`, and `equals` uses `instanceof Ticket` | Task 6 | [ ] |
| The template method: `effortEstimate()`, `baseEffort()` and `effortAdjustment()` | Task 5 | [ ] |

### A3. The three given ticket types

| Item | Brief | Done |
|:--|:--|:--:|
| `BugReport`, `FeatureRequest` and `Incident` are `final` and call `super(...)` | Tasks 10, 11 | [ ] |
| Each has at least one field of its own, used in its `effortAdjustment()` | Task 12 | [ ] |
| You can create one of each and print its effort | Task 5 | [ ] |

### A4. Design and progress

| Item | Brief | Done |
|:--|:--|:--:|
| A first UML class diagram in your README, in Mermaid `classDiagram`. It does not need to be perfect, but it must match your code. | Section 7 | [ ] |
| A `PROGRESS.md` entry for show and tell 1, with the headings **Done**, **Next** and **Stuck on** filled in | Section 7 | [ ] |

### A5. First tests

| Item | Brief | Done |
|:--|:--|:--:|
| JUnit 5 is set up, and a `TicketTest` class (or similar) runs | Section 6.3 | [ ] |
| At least 3 passing tests, named `methodName_situation_expectedResult`. For example: one bad-data test, one effort test, and one test that two different kinds of ticket with the same id are equal. | Section 6.3 | [ ] |

## B. Should have

| Item | Brief | Done |
|:--|:--|:--:|
| `Agent` with a name and a set of skills, and `equals` and `hashCode` based on a field that never changes | Tasks 34, 36 | [ ] |
| `Summarisable` written, and implemented by `Ticket` and `Agent` | Tasks 18 to 21, 37 | [ ] |
| `Escalatable` written, and implemented by `BugReport` and `Incident` only | Tasks 13, 22 to 26 | [ ] |
| The `label()` clash fixed in `BugReport` and `Incident`, calling both `super` versions | Task 27 | [ ] |
| Each ticket class overrides `toString()` and calls `super.toString()` | Task 9 | [ ] |
| `Ticket` implements `Comparable<Ticket>`, and you can say what your natural order is | Task 7 | [ ] |
| The agent is held as a field, and `getAgent()` returns an `Optional<Agent>` | Task 8 | [ ] |
| A plan for your own ticket type: its name, closed or open design, and its subclasses. It can be in your class diagram before it is in code. | Section 4.4 | [ ] |
| At least 6 passing tests, including the `label()` clash and `summaryLine` | Section 6.3 | [ ] |

## C. If you are ahead

| Item | Brief | Done |
|:--|:--|:--:|
| Your own ticket type in code, three levels deep, with one `super.effortAdjustment()` call | Tasks 14 to 17 | [ ] |
| A first draft of your collection choice table, with at least the waiting line, finding by id and undo. Saying which collection you **plan** to use, and why, is enough for now. | Sections 5.1, 7 | [ ] |
| A workflow diagram in Mermaid `stateDiagram-v2`, and `canTransition` written to match it | Section 7 | [ ] |
| Your help desk class started: `addAgent`, `submit`, `processIntake`, `add` and `findById`, with tests | Section 5 | [ ] |

## What to show in your 5 minutes

Have IntelliJ open, with your project and README ready, before your slot starts.

1. **Your repository (30 seconds).** Show the repository on GitHub, your commit history and the `st1` tag.
2. **Your class diagram (1 minute).** Talk us through your ticket classes and interfaces.
3. **Your code running (2 minutes).** Run a small `main` method, or your tests, that creates one of each ticket type, prints each ticket and its effort, and shows one bad ticket being rejected. If you have fixed the `label()` clash, show it.
4. **Your `PROGRESS.md` (1 minute).** Tell us what is done, what is next and what you are stuck on.
5. **Feedback (30 seconds).** Write down what we tell you. After the lab, add it under **Feedback received** in your `PROGRESS.md`, and commit it.

You do not need `SeedData` or `Demo` yet. Those are for show and tell 2.

## Before the Christmas break

Show and tell 2 is in **Semester 4, Week 1**, straight after the break. By then, at least 80% of your final work should be done, including every Core method (see the [show and tell 2 checklist](ica2_show_and_tell_2_checklist.md)). Use the break to:

- [ ] Finish everything in A and B, and act on your feedback.
- [ ] Build your own ticket type and write tests for it.
- [ ] Write your collection choice table before you write the help desk class. Choosing the collections is the main thing this project assesses.
- [ ] Start the Core help desk methods in the order of the table in section 5 of the brief.
- [ ] Commit in at least two different weeks over the break. You need commits in at least 4 different weeks in total (section 10).
