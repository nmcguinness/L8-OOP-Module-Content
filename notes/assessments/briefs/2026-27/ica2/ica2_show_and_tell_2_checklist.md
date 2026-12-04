---
title: "ICA2 - Show and Tell 2 Checklist"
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

# ICA2 - Show and Tell 2 Checklist

Show and tell 2 is in your **Semester 4, Week 1 lab**, one week before the final hand-in. You get a 5-minute slot to run your demo, talk through your `PROGRESS.md` entry, and get feedback while you still have time to act on it.

Show and tell 2 is **not graded**. By this point, **at least 80% of your final work should be done**. This checklist shows you what that 80% is, and what is left for the last week.

> [!IMPORTANT]
> The show and tell is not graded, but attending it, with a `PROGRESS.md` entry and the tag `st2` pushed, is a **must-have** (brief, section 10). If you miss it without an excused absence, your project is not graded.

## How to use this checklist

The checklist has two parts.

| Part | What it means |
|:--|:--|
| **A. Done by show and tell 2** | This is the 80%. Everyone should have all of it. Anything missing goes at the top of the **Next** heading in your `PROGRESS.md`. |
| **B. Done by the hand-in** | This is the last 20%. Most of it depends on work in part A, or on the feedback you get at show and tell 2. |

The task numbers, such as **Task 5**, are the numbered requirements in the brief. If you finished something from the show and tell 1 checklist, it still counts here: check that it still works.

## A. Done by show and tell 2

### A1. Repository and progress

| Item | Brief | Done |
|:--|:--|:--:|
| Tag `st2` pushed **before** your lab, and checked on GitHub. The [setup guide, Part 7](ica2_github_setup.md#part-7---push-a-show-and-tell-tag) shows how. | Section 10 | [ ] |
| At least 20 commits so far, made in at least 3 different weeks. You need 30 commits in 4 different weeks by the hand-in. | Section 10 | [ ] |
| The project compiles, and `Demo` runs, from a fresh clone | Section 10 | [ ] |
| Your show and tell 1 entry in `PROGRESS.md` has its **Feedback received** heading filled in | Section 7 | [ ] |
| A new `PROGRESS.md` entry for show and tell 2, with **Done**, **Next** and **Stuck on** filled in | Section 7 | [ ] |
| No streams anywhere in your code | Section 5.1 | [ ] |

### A2. Ticket classes

| Item | Brief | Done |
|:--|:--|:--:|
| `Ticket`, the enums and the three given ticket types are finished | Tasks 1 to 13 | [ ] |
| Your own ticket type is finished and three levels deep, with at least one `super.effortAdjustment()` call | Tasks 14 to 17 | [ ] |

### A3. Interfaces, `Agent` and commands

| Item | Brief | Done |
|:--|:--|:--:|
| `Summarisable` and `Escalatable` are finished, and the `label()` clash is fixed | Tasks 18 to 27 | [ ] |
| `TicketFilter` has `and`, `or` and `negate`, and at least four static filter makers | Tasks 28, 29 | [ ] |
| You create filters with lambdas, and you have written one filter as an anonymous class | Task 30 | [ ] |
| `escalationReport()` uses `instanceof` pattern matching, and `totalEffort()` uses no `instanceof` | Tasks 31, 32 | [ ] |
| No constants in any interface | Task 33 | [ ] |
| `Agent` is finished | Tasks 34 to 37 | [ ] |
| The status, assign and your own command classes work, and each one changes a ticket only through the desk | Tasks 38 to 40 | [ ] |

### A4. Every Core help desk method

Each method must follow the rules at the top of `HelpDesk` and any constraint in its TODO entry.

| Group | Core methods | Done |
|:--|:--|:--:|
| Agents, the waiting line, and finding tickets | `addAgent`, `submit`, `processIntake`, both versions of `add`, `findById`, `findAll` | [ ] |
| Changes | `execute`, `undo`, `canTransition` | [ ] |
| Workflow | `insertFollowUps`, `archiveDone` | [ ] |
| Manager's questions | `countByStatus`, `allTags`, `groupByTag`, `postedBetween`, `nextForTriage`, `bestAgentFor`, `totalEffort`, `escalationReport` | [ ] |

Check these rules across the whole help desk (section 5.1):

| Rule | Done |
|:--|:--:|
| You use at least one list, one queue or deque, one set, one map, and one sorted or priority-ordered collection | [ ] |
| No method hands out the desk's own collections | [ ] |
| An unknown id never causes `null` to be returned, and a `null` argument throws `IllegalArgumentException` | [ ] |
| Every extra collection, such as a map from id to ticket, stays up to date when a ticket is added, changed or archived | [ ] |
| You never change a ticket while it is inside a sorted collection | [ ] |
| You remove items while looping without causing a `ConcurrentModificationException` | [ ] |

### A5. Extended methods

Only for students aiming above the Satisfactory (C) band. If you are aiming for C, all your Core work is your 80%, so skip this part.

| Item | Done |
|:--|:--:|
| At least **5** of the 9 Extended parts work and have tests: the sorting `findAll`, `redo`, the 20-change limit, `timeline`, `partitionByAssignment`, `compareTags`, `workloadByAgent`, `oldestOpen` and `effortRanking` | [ ] |
| Start with `redo` and the 20-change limit. They build on the undo you already have. | [ ] |

### A6. Sample data and demo

| Item | Brief | Done |
|:--|:--|:--:|
| `SeedData` creates at least 25 valid tickets and at least 4 agents, with at least 3 tickets of each concrete ticket class | Section 6.1 | [ ] |
| `SeedData` has at least 6 bad tickets, each breaking a different rule, with each error message caught and printed | Section 6.1 | [ ] |
| `Demo` runs numbered scenarios with clear headings: one for each step in section 2.2 and each question in section 2.3 that you have built, one for bad data, and one for the `label()` clash | Section 6.2 | [ ] |

### A7. Tests and coverage

| Item | Brief | Done |
|:--|:--|:--:|
| At least 20 JUnit 5 tests, all passing, named `methodName_situation_expectedResult` and laid out as Arrange, Act, Assert | Section 6.3 | [ ] |
| At least four test classes (tickets, interfaces, changes and questions), each with its minimum number of tests | Section 6.3 | [ ] |
| Help desk tests use a variable of type `HelpDesk` | Section 6.3 | [ ] |
| A coverage report committed in `reports/coverage/`, with the figure written in your README. Aim for 75% now, so the last week is not spent on tests. | Section 6.3 | [ ] |

### A8. README

| Item | Brief | Done |
|:--|:--|:--:|
| `README.md` and `PROGRESS.md` are in the top folder, next to `pom.xml`, and the README shows on the front page of your repository on GitHub | Section 7.1 | [ ] |
| The README has a heading for every section in the section 7 table, in the same order | Section 7.1 | [ ] |
| Screenshots are in `docs/images/`, each shown with an HTML `<img>` tag that has alt text | Section 7.1 | [ ] |
| Overview written | Section 7 | [ ] |
| Collection choice table complete for every Core job | Section 7 | [ ] |
| Design decisions (a) to (f) drafted | Section 7 | [ ] |
| At least one debugging log entry, with a screenshot | Section 7 | [ ] |
| AI declaration included | Sections 7, 11 | [ ] |

### A9. Diagrams

Open your repository on GitHub to check these. A diagram that does not appear as a picture on GitHub does not count.

| Item | Brief | Done |
|:--|:--|:--:|
| Both diagrams are written in Mermaid, inside your README, in a ` ```mermaid ` code block, not as picture files | Section 7.2 | [ ] |
| GitHub draws both diagrams as pictures, with no error box | Section 7.1 | [ ] |
| Each diagram has `accTitle` and `accDescr` on its first lines | Section 7.2 | [ ] |
| Each diagram has a **Diagram description** paragraph under it, that describes the relationships, not the picture | Section 7.2 | [ ] |
| **Class diagram:** it shows every class and interface in `ica2.model` and `ica2.api`, the enums, your help desk class and your command classes | Section 7 | [ ] |
| **Class diagram:** it includes your own ticket type and the classes below it, three levels deep | Sections 4.4, 7 | [ ] |
| **Class diagram:** each class is marked `<<sealed>>`, `<<non-sealed>>`, `<<final>>`, `<<abstract>>`, `<<interface>>` or `<<enumeration>>`, as it is in your code | Section 7.2 | [ ] |
| **Class diagram:** "extends" and "implements" use the right arrows (solid and dashed lines) | Section 7.2 | [ ] |
| **Class diagram:** each field that holds another object uses a diamond. You chose hollow or filled for each one, and can explain why. | Section 7.2 | [ ] |
| **Class diagram:** it matches your code as it is now, not the plan you drew before show and tell 1 | Section 7 | [ ] |
| **Workflow diagram:** it is a `stateDiagram-v2` with the four `Status` values, and shows where a new ticket starts | Section 7.2 | [ ] |
| **Workflow diagram:** every arrow is a change your `canTransition` allows, and every change it allows has an arrow | Section 7.2 | [ ] |

## B. Done by the hand-in

| Item | Brief | Done |
|:--|:--|:--:|
| Act on your show and tell 2 feedback, and record it under **Feedback received** in `PROGRESS.md` | Section 7 | [ ] |
| Finish the Extended methods you are going to build, with their tests and `Demo` scenarios | Sections 5, 6 | [ ] |
| Add the rows for your Extended methods to the collection choice table | Section 7 | [ ] |
| Coverage at least 75%, with the final report committed and a screenshot in your README | Section 6.3 | [ ] |
| Second debugging log entry | Section 7 | [ ] |
| Both diagrams and their descriptions updated for your final code, including your Extended methods and any feedback from show and tell 2 | Sections 7, 7.2 | [ ] |
| Testing and Reflection sections written. The reflection must say what you changed after the show and tell feedback. | Section 7 | [ ] |
| Every README section within its word count | Section 7 | [ ] |
| At least 30 commits, made in at least 4 different weeks | Section 10 | [ ] |
| Every item in the hand-in checklist done, and the tag `final` pushed | Section 10 | [ ] |
| Interview slot booked on Moodle | Section 9 | [ ] |

## What to show in your 5 minutes

Show and tell 2 is practice for your interview. Have IntelliJ open, with `Demo` ready to run, before your slot starts.

1. **Your `Demo` (2 minutes).** Run it. We will ask you to jump to one or two scenarios, as we will in the interview.
2. **One collection choice (1 minute).** Pick one row of your collection choice table. Show the code, and explain why that collection suits the job.
3. **Your tests and coverage (1 minute).** Run your tests, and show your coverage figure.
4. **Your `PROGRESS.md` (30 seconds).** Tell us what is left and what you are stuck on.
5. **Feedback (30 seconds).** Write down what we tell you. After the lab, add it under **Feedback received** in your `PROGRESS.md`, and commit it.
