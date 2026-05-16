# Design

This folder holds **Phase 2 (Design)** artifacts, organized per iteration:

```
design/
├── iteration-1/
│   ├── class-diagram.md
│   ├── data-model.md
│   ├── api-contract.md
│   ├── prompt-architecture.md
│   └── audit.md
├── iteration-2/
│   └── ...
```

Per **P-013** (Design Artifacts Are Subjects for Automated Quality Auditing), each design artifact set should include an `audit.md` evaluating the design against:

- **SOLID principles** (where OO applies)
- **Coupling and cohesion**
- **Database normalization** (where data models apply)
- **API design smells** (where contracts apply)
- **Prompt engineering quality** (for AI components — clarity, structure, guardrails per P-016)

Per **P-015** (Design Just Enough for the Next Iteration), design only what Iteration N needs. Resist designing for hypothetical future iterations.
