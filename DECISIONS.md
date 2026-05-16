# DECISIONS.md

Project-level decision log for **ExamPad**, maintained per AI-SDLC principles **P-002** (Decisions Are Data) and **P-004** (DECISIONS.md Is the Seed).

Each entry follows the Decision Intelligence System (DIS) schema:

- **Context** — what situation led to this decision; what problem were you solving?
- **Decision** — what was decided; stated clearly and unambiguously
- **Alternatives** — what other options were considered; why were they rejected?
- **Consequences** — what does this decision enable; what does it constrain or make harder?
- **AI suggested?** — was this AI-suggested or human-decided; was the AI suggestion accepted or modified?
- **Outcome** — filled after implementation; did the decision work out; what was learned?

Status legend: **CLOSED** = decided and committed · **OPEN** = pending · **REVISITED** = changed by a later decision (with cross-reference)

---

## D-001 — Adopt the AI-SDLC framework for ExamPad

**Status:** CLOSED — 2026-05-14

**Context.** ExamPad is being initiated as a new project. The author has previously developed projects using ad-hoc AI-assisted workflows and has, in parallel, codified a structured development process (AI-SDLC v2026-04). A decision was needed on whether to apply this framework to ExamPad from day one or to treat ExamPad as a more informal exploration.

**Decision.** ExamPad will be developed under the AI-SDLC framework from Phase 0 onward. The framework's 7 phases, 17 principles (with P-017 added during this project), iteration model, and decision-logging discipline apply.

**Alternatives.**
1. *Informal AI-assisted development* — rejected because the project has multiple distinct components (editor, grader), multi-language scope, and on-premises deployment, all of which benefit from explicit design and decision tracking.
2. *Lighter-weight process (e.g., issue tracker only)* — rejected because the educational use case demands defensible grading, which in turn demands traceable design decisions.

**Consequences.**
- Enables: structured artifacts (vision, requirements, design) that double as precision prompts for AI (P-012); auditable decision history; pedagogical value as a worked example for CIS501.
- Constrains: every iteration must produce explicit Phase 1 and Phase 2 artifacts before development; introduces process overhead the author considers worthwhile.

**AI suggested?** Human-decided. AI confirmed the fit and helped structure Phase 0.

**Outcome.** *To be filled after Iteration 1 completes (Phase 6 Reflect).*

---

## D-002 — Multi-language scope: C, C#, Python initially; Java planned

**Status:** CLOSED — 2026-05-14

**Context.** The author teaches multiple programming courses across different languages and currently runs paper-based exams in each. The question was whether ExamPad should target a single language (simpler) or be designed as multi-language from the start (more useful, more complex). This decision shapes the rubric format, the editor's syntax highlighting, the grading prompts, and the long-term naming (linked to D-003 and to the "ExamPad" naming choice under P-007).

**Decision.** ExamPad targets **C, C#, and Python** as first-class languages, with **Java planned** as a near-future addition. The architecture must treat language as a parameter from day one — not as a feature added later.

**Alternatives.**
1. *C only* — rejected because it would force a rename and architectural rework as soon as the author wanted to use ExamPad in any non-C course.
2. *Fully language-agnostic from day one* — rejected as over-engineering per P-015 (design just enough); locks in unnecessary abstractions before any language is proven end-to-end.

**Consequences.**
- Enables: rubric format, prompt templates, and editor configuration to be parameterized by language; the name "ExamPad" remains valid.
- Constrains: every Phase 2 design artifact must consider whether it generalizes across the three target languages; AI grading prompts must be language-aware.

**AI suggested?** Human-decided based on teaching needs. AI flagged the architectural implication ("multi-language is a first-class requirement, not a future bolt-on").

**Outcome.** *To be filled after the second language is added (likely Iteration 3 or 4).*

---

## D-003 — Build C end-to-end first

**Status:** CLOSED — 2026-05-14

**Context.** Given D-002 (three-language scope), per P-015 (design just enough for the next iteration) we cannot design for all three languages simultaneously without violating the framework. A choice was needed for which language to take through the full pipeline first — grading, then editor, then end-to-end exam delivery.

**Decision.** Build the full ExamPad pipeline for **C first**, then extend to Python, then C#. Java follows when prioritized.

**Alternatives.**
1. *Python first* — rejected despite Python's simpler grammar making AI grading easier to validate. If we validate the grader on the easy case, we learn less about the hard case.
2. *C# first* — rejected; no strong reason to choose it ahead of C or Python.

**Consequences.**
- Enables: the project stays loyal to its founding insight (the student stress quote was C-on-paper); validates AI grading on the hardest grammar (C, with pointers and undefined behavior) before easier ones.
- Constrains: Iteration 1 grading prompts and rubric templates are C-specific; multi-language generalization is deferred to Iteration 3+.

**AI suggested?** AI-suggested with three reasons (loyalty to founding insight; C is the hardest grading case; stakeholder voice is C-flavored). Human-accepted without modification.

**Outcome.** *To be filled after Iteration 1 completes.*

---

## D-004 — LLM hosting strategy (OPEN)

**Status:** OPEN — to be closed in Phase 1 or Phase 2 of Iteration 1

**Context.** ExamPad will be deployed on an institutional NVIDIA GPU server on a private network. This hardware makes self-hosting an open-source LLM feasible. However, AI grading quality on subtle C bugs (pointer errors, undefined behavior, off-by-one errors in pointer arithmetic) may differ significantly between a self-hosted open model and a frontier cloud API (Anthropic, OpenAI). FERPA considerations also favor keeping student work on-premises. The decision affects architecture, cost, ops burden, and grading quality. It is intentionally being kept open at Phase 0 to preserve optionality.

**Decision.** *Pending.* Three live options:
- **Option A — Self-hosted on NVIDIA from day one.** FERPA-friendly, no per-call cost, full control. Risk: grading quality.
- **Option B — Cloud API first, validate, then migrate.** Validates rubric-driven grading on a known-strong model before infrastructure investment. Aligns with P-005 (validate interaction before optimizing). Risk: student code leaves on-premises during validation.
- **Option C — Hybrid.** Cloud API for development/validation; self-hosted for production exam delivery. Highest engineering cost.

**Alternatives.** *Same as above. Decision is which to commit to.*

**Consequences.** *Will be filled when closed.*

**AI suggested?** *N/A until closed.*

**Outcome.** *N/A until closed.*

---

## D-005 — Iteration 1 scope: grading prototype, C only, no editor

**Status:** CLOSED — 2026-05-14

**Context.** Per P-005 (validate interaction before optimizing performance) and P-015 (design just enough for the next iteration), Iteration 1 must target the highest-risk concept first. Across ExamPad's components, **AI grading quality** is the project's primary risk — a polished editor is wasted effort if the grading turns out to be unreliable. The editor is a known engineering quantity; the grader is the unknown.

**Decision.** **Iteration 1 = "Grading prototype, C only."** Inputs are one rubric, one solution key, and a small batch of past C submissions. Outputs are per-criterion grades with confidence flags. No editor, no UI, no multi-language support. CLI or notebook is sufficient.

**Alternatives.**
1. *Even smaller — one C question end-to-end* — rejected as too small to learn anything generalizable about rubric design.
2. *Grading + simple editor* — rejected as conflating two unknowns; if the iteration goes badly, we wouldn't know which piece failed.

**Consequences.**
- Enables: fast validation of the project's riskiest assumption with minimal scaffolding; concentrates Iteration 1 effort on rubric format and grading prompt design.
- Constrains: students cannot use ExamPad after Iteration 1 — Iteration 2+ is required before any classroom use.

**AI suggested?** AI-suggested. Human-accepted without modification.

**Outcome.** *To be filled after Iteration 1 completes.*

---

*Last updated: 2026-05-14 (Phase 3, Project Setup)*
