# ShineRepo: Vibe Coding + Skills POC

This repository is a personal proof of concept for learning:

- Vibe coding workflows
- Skill-driven prompting and execution
- Fast iteration loops in a local code repo

The goal is not a polished product. The goal is to learn repeatable patterns that make coding with AI faster, clearer, and safer.

## What This Repo Covers

- How to structure prompts for coding tasks
- How to run small end-to-end flows (explore -> implement -> verify)
- How to use skills to standardize repeated tasks
- How to document decisions so future iterations are easier

## Repo Structure

```text
.
├── README.md
└── docs/
    ├── usage-flows.md
    └── skill-examples.md
```

## Quick Start

1. Clone the repository.
2. Open it in your coding assistant environment.
3. Pick a flow from [`docs/usage-flows.md`](docs/usage-flows.md).
4. Try one prompt from [`docs/skill-examples.md`](docs/skill-examples.md).
5. Record what worked and what did not in your commit messages or notes.

## Learning Roadmap

1. Start with simple tasks: file creation, small refactors, docs updates.
2. Add verification habits: run commands, validate outputs, summarize changes.
3. Introduce skill-based workflows for repeated operations.
4. Add guardrails: tests, lint, CI, and clearer change boundaries.

## Suggested Next Additions

- A tiny sample app or script to practice implementation loops
- A `prompts/` folder with reusable task templates
- A `checklists/` folder for review and verification routines
- CI checks for linting and docs consistency

## Contributing (Personal Workflow)

When making changes in this repo:

1. Keep tasks small and scoped.
2. Prefer explicit prompts with acceptance criteria.
3. Verify with commands whenever possible.
4. Summarize outcomes and tradeoffs in concise notes.

---

This is a learning sandbox. Optimize for clarity, speed of feedback, and pattern discovery.
