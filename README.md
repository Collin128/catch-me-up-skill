# /catch-me-up

A Claude Code skill that runs a structured six-mode exploration of an unfamiliar repository — architecture, conventions, feature trace, syntax, testing, history — and prioritizes the **why** behind the implementation over the what.

## Credit

The prompt at the heart of this skill is taken **verbatim** from Priscila Andre de Oliveira's AI Engineer talk:

> **Source:** [Priscila Andre de Oliveira — AI Engineer talk](https://www.youtube.com/watch?v=li0SaBt9RDM)

All credit for the structure (the six exploration modes and the surrounding guidelines) goes to Priscila. This repo is just a thin Claude Code skill wrapper around her prompt — parallelized via Explore subagents, with a fixed output schema and a few opinionated rules around `file:line` citations and explicit uncertainty.

## What it does

Invoke `/catch-me-up` (optionally with a feature/path argument) in Claude Code from any repo. The skill fans out five `Explore` subagents in parallel — architecture, conventions, syntax, testing, history — and asks you which feature or code path to trace for mode 3. It then synthesizes a single report with `file:line` citations, a "Things I'm not sure about" section, and suggested next reads.

Examples:

```
/catch-me-up
/catch-me-up the auth flow
/catch-me-up src/payments/webhook_handler.py
```

## Install (Claude Code)

```bash
mkdir -p ~/.claude/skills/catch-me-up
curl -fsSL https://raw.githubusercontent.com/Collin128/catch-me-up-skill/main/SKILL.md \
  -o ~/.claude/skills/catch-me-up/SKILL.md
```

Restart Claude Code (or wait for the next session). Confirm with `/catch-me-up` in any repo.

## The prompt (Priscila's original)

```
Goal: I am a new contributor. Catch me up on this repository. Please analyze it based on the following exploration modes:

1. Architecture: Describe the high-level system design and key architectural patterns.
2. Conventions: Identify established coding standards, naming conventions, and style guides.
3. Feature Traces: Explain the request/data flow for [specific feature/path].
4. Syntax: Highlight any specific language features, libraries, or paradigms being used.
5. Testing: Explain how this project is tested and the role of mocks/simulators.
6. History: Summarize the evolution of this component or any known historical "gotchas."

Guidelines:
- If you are unsure, state so.
- Prioritize clarity and visualize the flow where possible.
- Help me understand the why behind the implementation, not just the what.
```

## License

MIT — see [LICENSE](LICENSE). Priscila's prompt is reproduced with attribution; the skill scaffolding around it is mine to relicense.
