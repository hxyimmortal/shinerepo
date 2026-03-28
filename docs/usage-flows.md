# Usage Flows

This document provides practical vibe coding workflows you can run in this repo.

## Flow 1: Explore -> Plan -> Edit -> Verify

Use this for most small coding tasks.

1. Explore
- Ask the assistant to inspect relevant files and summarize current behavior.

2. Plan
- Request a short implementation plan with assumptions and edge cases.

3. Edit
- Apply focused changes in one pass.

4. Verify
- Run checks (`tests`, `lint`, or quick commands) and summarize results.

Example prompt:

```text
Inspect the repo and add a small docs improvement.
Then run verification commands and summarize exactly what changed.
```

## Flow 2: Bugfix Loop

Use this when something is broken.

1. Reproduce
- Capture exact command + output.

2. Isolate
- Find the smallest code region causing the bug.

3. Patch
- Make minimal changes first.

4. Re-run
- Reproduce again and confirm the fix.

5. Explain
- Document root cause and why the fix is safe.

Example prompt:

```text
Reproduce the issue, identify root cause, implement a minimal fix,
and show before/after verification output.
```

## Flow 3: Feature Spike (POC-First)

Use this for experimentation.

1. Define a narrow success condition.
2. Build the smallest end-to-end version.
3. Capture limitations and unknowns.
4. Decide whether to keep, refactor, or discard.

Example prompt:

```text
Create a proof-of-concept for <feature> with minimal files.
Prioritize clarity over architecture. Add a short limitations section.
```

## Flow 4: Skill-Driven Repetition

Use this when you notice repeated task types.

1. Identify repetitive patterns.
2. Draft a reusable skill instruction.
3. Run it on two different tasks.
4. Refine the skill based on failures.

Example prompt:

```text
Apply a repeatable workflow for docs updates:
scan current files, propose edits, apply changes, then verify links.
```

## Verification Checklist

Before finishing a task, check:

- Scope is limited to the requested objective
- Files changed are expected and reviewed
- Commands run successfully (or failures are explained)
- Summary includes assumptions and remaining risks
