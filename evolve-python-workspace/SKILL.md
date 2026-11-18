---
name: evolve-python-workspace
description: "Evolve a Python workspace: add or move members, maintain ownership and dependency boundaries, and close substantive development tasks by updating docs and recording actionable follow-ups. Use during architectural changes, development closeout, or commit preparation; follow Conventional Commits when committing."
---

# Evolve a Python workspace

For structural changes, inspect project instructions, affected manifests, and ownership
records. For substantive task closeout, inspect the working tree and existing backlog.
Use the project's paths, task names, and conventions. Scale bookkeeping to the change.

## Evolve architecture

Read [member evolution](references/member-evolution.md) when adding, splitting, or moving
code. Maintain explicit ownership, an acyclic dependency graph, member-owned runtime
dependencies, stable public imports, and correct namespace packaging. Update the ledger
and lockfile when relevant. Add no placeholder members merely to imitate a larger system.

## Close substantive work

Before declaring completion:

1. Verify the changed behavior with focused tests and relevant lint/type/packaging checks.
   Report actual results and any coverage limitations. Do not claim unrun checks passed.
2. Update docs affected by observable behavior, commands, configuration, or architecture.
   Update an existing reusable skill when its procedure changed; do not duplicate it.
3. Review findings discovered during this task. Resolve findings needed for the current
   goal. Record useful out-of-scope improvements in `docs/development/next-steps.md`.
4. Remove completed backlog items. Add a concise changelog entry for meaningful delivered
   behavior, using the project's existing format. Record implementation history there
   rather than leaving completed items in the open-work list.

Read [follow-up quality](references/follow-ups.md) when creating or consolidating items.
A good item names the concrete problem, evidence, next action, and completion criteria.
Include affected paths, dependencies, and priority only when they improve execution.
Deduplicate first. No findings is a valid outcome; do not invent work to satisfy a ritual.

## Commit conventions

When a commit is part of the task, follow
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```text
type(scope): concise summary
```

Use the project's types and an optional scope. Write a short imperative summary of the
staged change, such as `fix(config): reject unknown keys`. Use `feat` for new behavior,
`fix` for corrections, and `style` for formatting. Mark a breaking change with `!` or a
`BREAKING CHANGE:` footer and explain migration. Separate the subject, optional rationale,
and footers with blank lines. Review the staged diff for cohesion and report only checks
that ran. Apply the convention to the final message in squash workflows.

## Keep the responsibility discoverable

In a new project, add this short convention to its agent instruction file; in an existing
project, merge it with equivalent guidance instead of repeating it:

> After substantive work, update affected docs and record actionable, evidence-backed
> follow-ups in the development backlog. Deduplicate existing items, remove completed
> work, and record meaningful delivered changes in the changelog. Do not invent follow-ups.

Report the change, checks, and concrete remaining work. For a requested consolidation
of accumulated guidance, use `dream-project-knowledge` when available.
