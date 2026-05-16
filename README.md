# ExamPad

**A paperless code-exam platform with rubric-driven AI grading.**

ExamPad lets students write code in a distraction-free, no-compile editor and lets instructors grade submissions with AI assistance guided by structured rubrics — closing the gap between how students *practice* programming (on computers) and how they are *assessed* (on paper).

---

## Why this exists

Programming students practice code on computers every day, then take exams on paper. This creates a structural mismatch: stress for students, slow inconsistent grading for instructors, and feedback that is necessarily terse. The conventional fix — adding a compile button — restores practice/exam parity but introduces a different stressor (live compiler errors during a timed exam). ExamPad addresses all three problems together: a no-compile editor for the student experience, and rubric-driven AI grading for the instructor experience.

The project anchor is a student observation:

> *"Why are exams on paper if we practice on the computer all the time?"*

Any design decision that weakens the student's answer to this question is a regression.

For the full project rationale, see [`docs/vision/ExamPad_Phase0_Vision_v1.md`](docs/vision/ExamPad_Phase0_Vision_v1.md).

---

## Project status

| Item | Status |
|---|---|
| Framework | AI-SDLC (v2026-04, 17 principles — local addition of P-017) |
| Current phase | Phase 3 — Project Setup (in progress) |
| Current iteration | Iteration 1 — *Grading prototype, C only* (not yet started) |
| Version | v0.1.0-pre (no release yet) |
| Languages targeted | C (first), C#, Python; Java planned |
| Deployment target | On-premises NVIDIA GPU server, private network (DNS TBD) |

---

## How this repo is organized

This repo follows the AI-SDLC framework. Folders map to phases:

```
exampad/
├── README.md                  ← you are here
├── DECISIONS.md               ← project-level decision log (P-002, P-004)
├── .gitignore
│
├── docs/
│   ├── vision/                ← Phase 0 artifacts (once per project)
│   ├── requirements/          ← Phase 1 artifacts (per iteration)
│   ├── design/                ← Phase 2 artifacts (per iteration)
│   ├── decisions/             ← Per-decision detailed records (optional, used when DECISIONS.md entry needs more depth)
│   └── process/               ← Branching strategy, SemVer policy, how-to-contribute
│
├── grader/                    ← Iteration 1 lives here (AI grading pipeline)
├── editor/                    ← Future iteration (student-facing exam editor)
├── rubrics/                   ← Rubric templates and per-exam rubric files
└── samples/                   ← Sample exam questions and past student submissions for grading validation
    └── c/
```

### Navigating by phase

- **Phase 0 (Vision):** `docs/vision/`
- **Phase 1 (Requirements):** `docs/requirements/iteration-N.md`
- **Phase 2 (Design):** `docs/design/iteration-N/` — class diagrams, schemas, API contracts, wireframes
- **Phase 3 (Project Setup):** this README, `DECISIONS.md`, `docs/process/`
- **Phase 4 (Development):** `editor/`, `grader/`, etc. — actual code
- **Phase 5 (Release):** Git tags following SemVer; release notes in `docs/process/releases.md`
- **Phase 6 (Reflect):** appended to `DECISIONS.md` outcomes; new principles fed back to the framework

---

## Development process at a glance

- **Branching:** `main` (production), `develop` (integration), `feature/<name>` (per iteration or change). See [`docs/process/branching.md`](docs/process/branching.md).
- **Versioning:** SemVer. New feature → MINOR; bug fix → PATCH; breaking change → MAJOR.
- **Decisions:** Every significant engineering decision goes in [`DECISIONS.md`](DECISIONS.md) using the AI-SDLC DIS schema (Context, Decision, Alternatives, Consequences, AI suggested?, Outcome).
- **Iteration cadence:** Phases 1, 2, 4, 5, 6 repeat per iteration. Design just enough for the next iteration (P-015).

---

## Out of scope (v1)

- Live code compilation or execution
- Plagiarism detection
- Anti-cheating / proctoring (assumed handled by the exam environment)
- LMS auto-submission of grades
- AI-assisted rubric authoring
- Student-facing AI feedback during the exam

---

## Author

Jorge Valenzuela
