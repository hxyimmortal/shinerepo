# Skill Examples

This document gives prompt examples you can reuse to learn skill-based coding workflows.

## 1) Repo Orientation Skill

Intent: quickly understand an unfamiliar repo before editing.

Prompt template:

```text
Act as a repo orientation skill.
1. List key files and directories.
2. Summarize architecture in 5 bullets.
3. Identify 3 safe starter tasks.
4. Suggest one high-value cleanup.
```

Expected output:

- Fast structural summary
- Low-risk first changes
- Concrete next action

## 2) Focused Edit Skill

Intent: make precise, low-noise modifications.

Prompt template:

```text
Act as a focused edit skill.
Only change files required for this task: <task>.
Before editing, state intended files.
After editing, summarize each file change in one line.
```

Expected output:

- Controlled file scope
- Clear before/after explanation
- Easier review

## 3) Verification Skill

Intent: make every change testable.

Prompt template:

```text
Act as a verification skill.
After code changes:
1. Run relevant commands.
2. Report pass/fail status.
3. If failure occurs, provide likely root cause.
4. Propose the smallest fix.
```

Expected output:

- Reproducible validation
- Honest failure handling
- Actionable follow-up

## 4) Review Skill

Intent: get bug-risk feedback before merging.

Prompt template:

```text
Act as a code review skill.
Prioritize findings over summary.
List issues by severity with file references.
Call out missing tests and behavior regressions.
```

Expected output:

- Bug-focused review
- Priority-ordered findings
- Clear risk visibility

## 5) Docs Skill

Intent: keep docs aligned with code.

Prompt template:

```text
Act as a docs maintenance skill.
Update README and docs for this change.
Keep language concise and practical.
Include quick-start steps and troubleshooting notes.
```

Expected output:

- Updated onboarding guidance
- Better discoverability
- Reduced drift between code and docs

## How to Improve These Skills Over Time

1. Save prompts that worked.
2. Track where outputs were vague or wrong.
3. Add constraints that prevent repeated mistakes.
4. Re-test prompts on a new task every week.
5. Keep templates short, explicit, and measurable.
