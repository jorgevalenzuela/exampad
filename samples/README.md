# samples/

Sample exam questions and student submissions used for **validating the grader** and for development/test fixtures.

## Structure

```
samples/
├── c/
│   ├── questions/        # Exam question prompts
│   ├── solution-keys/    # Instructor-authored reference solutions
│   ├── fixtures/         # Synthetic submissions (safe to commit)
│   └── real-submissions/ # Anonymized real student work (NEVER COMMIT — see .gitignore)
```

## Privacy / FERPA discipline

- **Synthetic fixtures** are hand-crafted or AI-generated submissions designed to exercise specific grading scenarios (correct, partially correct, common bugs, edge cases). These are safe to commit.
- **Real student work** — even anonymized — must **never** be committed to this repo. It is gitignored at `samples/**/real-submissions/`. Use it locally on the instructor's machine only.
- This is a Phase 0 constraint inherited from the educational context. It will be formalized in Phase 1 (non-functional requirements) of Iteration 1.
