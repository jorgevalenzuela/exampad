# ExamPad — Phase 0 Vision Document

**Project:** ExamPad
**Author:** Jorge Valenzuela
**Framework:** AI-SDLC (v2026-04)
**Phase:** 0 — Vision
**Date:** May 14, 2026
**Status:** Draft v1 — for review

---

## Vision Statement

ExamPad is a paperless code-exam platform that lets students write code in a distraction-free, no-compile editor and lets instructors grade submissions with rubric-driven AI assistance — closing the gap between how students *practice* programming (on computers) and how they are *assessed* (on paper), while reducing instructor grading time and increasing grading consistency.

## Problem Definition

Programming courses face a structural mismatch in assessment. Students practice code on computers every day of the semester, then are asked to demonstrate mastery by writing code on paper under exam conditions. This creates three compounding problems:

1. **Student stress and authenticity gap.** Writing code on paper is unlike any other activity in the course. Students lose the muscle memory and editing affordances they have spent the semester developing. As students themselves observe: *"Why are exams on paper if we practice on the computer all the time?"*

2. **Instructor grading burden.** Hand-grading code exams is slow, inconsistent across submissions and graders, and produces feedback that is necessarily terse given the time available — even though richer feedback would have higher pedagogical value.

3. **The "fix" most tools reach for makes #1 worse.** Adding a compile button restores the practice/exam parity but reintroduces a different stressor: the live feedback loop of compiler errors during a timed assessment, which is documented to increase test anxiety rather than reduce it.

ExamPad addresses all three problems together: a no-compile editor for the student experience, and rubric-driven AI grading for the instructor experience.

## Stakeholders and Primary Needs

| Stakeholder | Primary need | Key acceptance signal |
|---|---|---|
| **Instructor** (Jorge, and peers teaching C / C# / Python / Java) | Reduce grading time without sacrificing grading judgment; produce consistent, defensible grades; give students richer feedback than time would otherwise permit | "I trust the AI's first pass enough to spot-check rather than re-grade from scratch." |
| **Students** (test-takers) | Take a code exam in an environment that feels like how they actually write code, without the stress of a live compiler and without the artificiality of paper | "The exam felt like coding, not like translation." |
| **TAs / Graders** | Apply the same rubric the instructor used; spend their grading time on judgment calls, not transcription or mechanical scoring | "The AI handled the obvious cases — I focused on the ambiguous ones." |

## Stakeholder Voice (verbatim)

> *"Why are exams on paper if we practice on the computer all the time?"*
> — student feedback cited by the instructor

This single observation is the project's anchor. Any design decision that would weaken the student's answer to this question is a regression.

## In Scope (initial)

- A web-based code editor for use during exams: syntax-highlighted, no compile button, save/submit only
- Multi-language support from day one: **C, C#, Python** in the initial scope; **Java** as a near-future addition
- An AI-assisted grading tool that accepts:
  - One or more instructor-authored solution keys
  - A structured rubric specifying *what to assess* (with weights/points) and *what to ignore* (e.g., missing semicolons, naming style)
  - A batch of student submissions
- Per-criterion grading output (not just a total score) with confidence flagging for human review
- Instructor and TA accounts with appropriate permissions

## Out of Scope (deliberately, for now)

- **Live code execution / compilation** — this is a deliberate pedagogical choice (P-006: Design decisions are teaching decisions), not a feature gap
- **Plagiarism detection** — important, but a separate problem
- **Anti-cheating / proctoring infrastructure** — assumed to be handled by the exam environment (lab, locked browser, in-person proctoring); ExamPad is not a proctoring tool
- **Auto-submission of grades to an LMS** — manual export is sufficient for v1; LMS integration is a candidate for a later iteration
- **Question authoring with auto-generated rubrics** — instructors author both for now; AI-assisted rubric authoring is a future iteration
- **Student-facing AI feedback during the exam** — the editor is deliberately quiet during the exam

## Guiding Principles (project-specific, applying AI-SDLC)

- **P-005 applies strongly:** validate the grading concept on real (past) submissions before optimizing the editor. The grading quality is the project's primary risk.
- **P-006 applies strongly:** the no-compile decision is a teaching decision and must be defended on pedagogical grounds, not just technical ones.
- **P-007 applied:** the name "ExamPad" is intentionally language-agnostic to support the multi-language scope.
- **P-015 applies:** start with C end-to-end, then add Python and C#. Don't design for all three at once.
- **P-016 applies strongly:** AI grading needs layered guardrails — structured rubric output, confidence scoring, distribution-tail human review, and instructor override.

## Success Criteria (vision-level, not yet testable requirements)

ExamPad v1 is successful when:

1. A student can take a C, C#, or Python exam in ExamPad and self-report lower stress than the paper equivalent.
2. The instructor's grading time on a batch of submissions is meaningfully reduced versus hand-grading, *with grades the instructor stands behind.*
3. Per-criterion AI grading is consistent enough across submissions that two TAs using the same rubric would converge on similar overall scores.
4. The grading output is rich enough that students receive substantive per-criterion feedback, not just a number.

These will be translated into testable requirements in Phase 1 of Iteration 1.

## Key Risks

| Risk | Mitigation strategy (to be detailed in design) |
|---|---|
| AI grading quality is insufficient on tricky cases (pointers in C, generics in C#, etc.) | P-005: prototype grading first on past submissions; P-016: layered guardrails and confidence flagging |
| Multi-language scope balloons the design | P-015: design just enough — start with C end-to-end, then add the next |
| The editor needs to be rock-solid under exam conditions | Build editor *after* grading concept is validated; treat exam-day reliability as a non-functional requirement, not a feature |
| Instructors at scale won't author rubrics well | Provide rubric templates and an audit pass (does this rubric cover the solution key?) |

## Deployment Context (foreshadowing — not a requirement)

ExamPad is anticipated to be deployed on an instructor-controlled, on-premises **NVIDIA GPU server** within a private institutional network, addressable initially by IP (DNS pending IT approval). The LLM hosting strategy is **hybrid and intentionally open** at the vision stage: self-hosted on the NVIDIA hardware, cloud API, or a mix. This decision will be made in Phase 1 (constraints) and Phase 2 (architecture), and tracked in `DECISIONS.md` as an open decision until then.

---

*End of Phase 0 Vision draft v1. Pending instructor review and edits before Phase 3 (Project Setup).*
