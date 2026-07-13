# Contributing to OpenHikmah

Thank you for your interest in contributing! These are the **default contribution guidelines** for the [OpenHikmah](https://github.com/OpenHikmah) organization. Individual repositories may provide their own `CONTRIBUTING.md` with project-specific details — when they do, that file takes precedence. Always read a repository's own guide first (for example, [open-hikmah's](https://github.com/OpenHikmah/openhikmah-web/blob/main/CONTRIBUTING.md)).

OpenHikmah builds tools that engage directly with the Qur'an and the Islamic scholarly tradition. Contributions touch both code and sacred content, so please read this guide fully before opening a pull request.

## Table of Contents

- [Ways to Contribute](#ways-to-contribute)
- [Getting Started](#getting-started)
- [Branch and Commit Conventions](#branch-and-commit-conventions)
- [Code Style](#code-style)
- [Theological Standards](#theological-standards)
- [Submitting a Pull Request](#submitting-a-pull-request)
- [Reporting Bugs & Requesting Features](#reporting-bugs--requesting-features)

---

## Ways to Contribute

You don't have to write code to help:

- **Code** — features, bug fixes, performance, tests, refactors.
- **Documentation** — clarify setup steps, fix typos, improve examples.
- **Design & UX** — flag confusing flows, propose improvements.
- **Theological review** — if you have knowledge of the Islamic sciences, help us verify that AI-generated content and divine-name data stay faithful to the tradition.
- **Triage** — reproduce bugs, confirm reports, and help others in [Discussions](https://github.com/orgs/OpenHikmah/discussions).

---

## Getting Started

1. **Fork** the repository and clone your fork.
2. Create a branch from `main` (see naming below).
3. Follow the repository's own README for setup (dependencies, environment variables, database, etc.).
4. Make your change **with tests**.
5. Make sure the project's lint, type-check, and test commands all pass locally.
6. Open a pull request against `main`.

For significant changes — new AI behaviour, new user-facing features, or changes to authentication flows — **open an issue first** to discuss the approach before you invest in the implementation.

---

## Branch and Commit Conventions

Branch names follow the pattern `<type>/<short-kebab-case-description>`:

```
feat/audio-recitation
fix/canvas-edge-overlap
chore/update-dependencies
docs/improve-readme
```

Commits follow [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(canvas): add edge label tooltip on hover
fix(search): prevent focus loss when query is in-flight
chore(deps): bump @anthropic-ai/sdk to 0.97.0
docs(names): add theological notes for Sifat al-Af'al
```

Common types: `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `ci`.

---

## Code Style

These defaults reflect how OpenHikmah projects are written; a repository may tighten or extend them.

- **TypeScript strict mode** — avoid `any`; never use `ts-ignore` without a comment explaining why.
- **Comment the *why*, not the *what*** — only where a constraint, an external-API quirk, or a security invariant is non-obvious.
- **Change code directly** — no feature flags or backwards-compatibility shims unless a maintainer asks for them.
- **Validate at the boundaries** — don't add error handling for scenarios the type system and framework already guarantee can't happen; do validate all external/user input.
- **Run lint, type-check, and tests before pushing** — CI will reject failures.

---

## Theological Standards

This is what sets OpenHikmah contributions apart. All AI prompts, divine-name descriptions, verse connections, and any content that frames or interprets the Qur'an must:

1. **Stay within the Maturidi / Hanafi tradition** — the theological framework of these projects. Don't introduce positions specific to another school without noting the difference, and never conflate schools.

2. **Maintain strict Tanzīh (transcendence)** — never describe divine attributes in ways that imply physical form, spatial location, or resemblance to created things (Tashbīh). Where projects feed this rule into AI prompts, keep that constraint intact.

3. **Use verified verse references** — never fabricate a Qur'an reference. References must be validated against canonical sources; if a reference cannot be verified, it must be rejected rather than displayed. In tests, use known-valid references (e.g. `2:255`, `1:1`, `112:1`).

4. **Treat Quranic text as sacred data** — even in test fixtures and mock data, use real or plausible Arabic. Never use placeholder strings like "lorem ipsum" in Arabic fields.

5. **Attribute translations correctly** — name the translation source. If you add a new source, document it clearly.

If a change affects theology or content framing, **say so explicitly in your pull request** and explain your reasoning. When unsure, open an issue and ask before building.

---

## Submitting a Pull Request

1. Ensure your branch is up to date with `main`.
2. Confirm lint, type-check, and tests pass locally.
3. Fill in the pull-request template completely — including the **AI / Theological changes** section.
4. Keep pull requests focused; smaller, single-purpose PRs are reviewed faster.
5. Do **not** add `Co-Authored-By` lines to commits.
6. Do **not** include secrets or real API keys in the diff.
7. A maintainer will review as soon as they can. Please be responsive to review feedback.

---

## Reporting Bugs & Requesting Features

- **Bugs** and **feature requests** — use the issue templates in the relevant repository.
- **Security vulnerabilities** — do **not** open a public issue. Follow the [security policy](SECURITY.md).
- **General questions** — start a thread in [Discussions](https://github.com/orgs/OpenHikmah/discussions).

By contributing, you agree that your contributions will be licensed under the same license as the repository you are contributing to. You also agree to abide by our [Code of Conduct](CODE_OF_CONDUCT.md).
