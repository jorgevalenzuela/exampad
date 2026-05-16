# Branching Strategy & SemVer Policy

This document captures the configuration management discipline for ExamPad, per AI-SDLC framework principles **P-011** (Tag Before You Transform) and **P-017** (Configuration Management Precedes Artifact Production).

---

## Branch model

| Branch | Purpose | Rules |
|---|---|---|
| **`main`** | Production-ready code only. | Never commit directly. Only receives merges from `develop`. Every merge to `main` is tagged. |
| **`develop`** | Integration branch. | Feature branches merge here first. Tested before merging to `main`. |
| **`feature/<name>`** | One branch per iteration or feature. | Created from `develop`. Merged back to `develop` when complete. Deleted after merge. |

### Naming feature branches

- Iterations: `feature/iteration-1-grader-c`, `feature/iteration-2-editor`, etc.
- Spikes / experiments: `feature/spike-<topic>`
- Bug fixes targeting a release: `bugfix/<short-name>`

---

## Release sequence (per iteration)

Per the AI-SDLC framework, every iteration ends with this sequence:

1. Merge `feature/<name>` → `develop`
2. Push `develop`
3. Merge `develop` → `main`
4. Push `main`
5. Tag SemVer on `main` (e.g., `v1.1.0`)
6. Push the tag
7. Return to `develop` for the next iteration's feature branch

---

## SemVer policy

ExamPad follows [Semantic Versioning](https://semver.org/) — `MAJOR.MINOR.PATCH`.

| Bump | When | Example |
|---|---|---|
| **MAJOR** | Breaking change — rubric format change, API incompatibility, complete UI redesign | `v1.x.x → v2.0.0` |
| **MINOR** | New feature, backwards-compatible | `v1.0.0 → v1.1.0` — adds Python support |
| **PATCH** | Bug fix, no new features | `v1.1.0 → v1.1.1` — fixes a prompt-injection edge case |

Pre-1.0 versions use `v0.x.y` where MINOR/PATCH still apply but API stability is not yet guaranteed.

### Anticipated version trajectory

- `v0.1.0` — End of Iteration 1 (grading prototype, C only, CLI)
- `v0.2.0` — End of Iteration 2 (likely: editor minimum viable, C only)
- `v0.3.0` — End of Iteration 3 (likely: end-to-end exam flow, C only)
- `v0.4.0` — Add Python support
- `v0.5.0` — Add C# support
- `v1.0.0` — Production-ready release for institutional use

This trajectory is indicative and subject to revision per P-015 (design just enough).

---

## Tag-before-transform discipline (P-011)

Any significant UI, architectural, or data-model change must be preceded by a SemVer tag on the prior stable state. A working version is a valuable asset — protect it before changing it.

In practice:

- Before a major refactor on `develop`, tag the current `main` state.
- Before changing the rubric format in a non-backwards-compatible way, tag both the code state and (if applicable) preserve the old rubric format documentation.

---

## Commit message convention

Use [Conventional Commits](https://www.conventionalcommits.org/) format:

- `feat: add rubric loader for C language`
- `fix: handle empty submissions in grader CLI`
- `docs: add D-006 on prompt-template versioning`
- `refactor: extract grading prompt builder`
- `test: add fixtures for pointer-grading edge cases`

The type maps loosely to SemVer:

- `feat:` → MINOR bump candidate
- `fix:` → PATCH bump candidate
- `feat!:` or `BREAKING CHANGE:` in footer → MAJOR bump candidate

---

*Last updated: 2026-05-14 (Phase 3, Project Setup)*
