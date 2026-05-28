---
name: catch-me-up
description: Use when the user is new to a repository, just cloned an unfamiliar codebase, switching to an unfamiliar area of a project, onboarding a contributor, or asking "what is this repo" / "how does this project work" / "catch me up". Runs a structured six-mode exploration (architecture, conventions, feature trace, syntax, testing, history) that prioritizes the *why* behind the implementation.
---

# Catch Me Up

Structured onboarding analysis of the current repository for someone new to it.

## Argument

Optional: a specific feature, path, or flow to trace (used for mode 3). Examples:

- `/catch-me-up` — full repo overview, ask the user which feature to trace
- `/catch-me-up the auth flow` — trace auth in mode 3
- `/catch-me-up exabase/scripts/discover_companies.py` — trace that file's data flow

If no argument is given, finish modes 1–2 first, then ask the user which feature/path they want traced before continuing.

## How to run

This is broad, parallelizable codebase research. Dispatch one **Explore** subagent per mode where it makes sense, in a single message, then synthesize. Six independent investigations × sequential reads = wasted time and context bloat in the main thread.

Suggested split:

1. **Architecture agent** — repo layout, entry points, services, data stores, external integrations. Draw a mental block diagram. Look for `README.md`, `CLAUDE.md`, `ARCHITECTURE.md`, `docs/`, top-level dirs, `package.json` / `pyproject.toml` / `Cargo.toml` workspaces.
2. **Conventions agent** — language(s), formatter/linter config, naming patterns, file organization, commit-message style. Look for `.editorconfig`, `.prettierrc`, `ruff.toml`, `eslint.config.*`, `CONTRIBUTING.md`, `documents/styleguide*`, `git log --oneline -50`.
3. **Feature-trace agent** — for the path/feature in the argument (or skip and ask later). Trace request → handler → data layer → response. Note every hop. Cite `file:line`.
4. **Syntax agent** — language features and libraries that would surprise a generalist (e.g. "this project uses Pydantic v2 discriminated unions", "edge functions are Deno not Node", "SQL uses Supabase RLS with advisory locks"). Highlight any non-idiomatic patterns the team has chosen on purpose.
5. **Testing agent** — test framework, where tests live, what's mocked vs. real, fixtures, CI config (`.github/workflows/`), how to run the suite. Flag if there are no tests — that itself is a finding.
6. **History agent** — `git log` for recent activity, find old `# TODO` / `# HACK` / `# XXX` / `# FIXME` comments, look for migration files or `CHANGELOG.md`, surface known gotchas. `git log --all --oneline | head -50` and `git log -p --follow <key-file>` are good starts.

Mode 3 depends on the user's answer if no argument was passed — dispatch the other five in parallel first.

## Output format

Write a single report back to the user with these sections (use H2 headers). Keep prose tight; use bullets and tables.

```
## 1. Architecture
[block diagram in ASCII or mermaid; key components; data stores; external deps]

## 2. Conventions
[language, formatters, naming, file layout — link to styleguide doc if one exists]

## 3. Feature Trace: <name>
[step-by-step request/data flow with file:line citations]

## 4. Syntax & Libraries
[non-obvious language features, paradigms, libraries the team uses on purpose]

## 5. Testing
[framework, layout, mocks vs. real, how to run, coverage gaps]

## 6. History & Gotchas
[recent activity, known sharp edges, deprecated paths, TODO/HACK clusters]

## Things I'm not sure about
[explicit list — bullet each unknown]

## Suggested next reads
[3–5 files the user should open themselves to build intuition]
```

## Iron rules

- **Prioritize *why* over *what*.** Code shows what; the user can read code. Your job is to explain the *reason* — the constraint, the past incident, the tradeoff the team made. If you can't explain why, say so.
- **State uncertainty explicitly.** Every claim you can't back from a file or commit goes in the "Things I'm not sure about" section. Do not paper over guesses.
- **Cite `file:line` for every concrete claim.** "The auth middleware injects user headers" is useless without `middleware.ts:42`.
- **Visualize the flow.** ASCII block diagrams or numbered hop lists for any data flow longer than two steps. A diagram beats a paragraph.
- **No filler.** If a mode has nothing surprising to report (e.g. "this repo uses standard Prettier defaults"), say that in one line and move on.
- **Project-specific docs win.** If the repo has a `CLAUDE.md`, `documents/`, `docs/`, or `ARCHITECTURE.md`, read those first — they almost certainly answer half the modes.

## When NOT to use

- User asks a narrow question ("where is X defined?") — just answer it; don't run six modes.
- User is mid-task and needs a quick fix — orientation isn't the bottleneck.
- Repo is one file — overkill.
