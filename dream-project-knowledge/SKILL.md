---
name: dream-project-knowledge
description: "Consolidate project knowledge from available conversations, memories, docs, agent instructions, and custom skills. Use when asked to dream, review accumulated lessons, correct stale guidance, or optimize durable project knowledge; not for ordinary implementation or indiscriminate history cleanup."
---

# Dream about project knowledge

Review the requested project in one bounded pass. Inspect available conversations or
supplied exports, accessible project memories, docs, agent instructions, and relevant
skills. Use supported memory tools and record gaps in coverage. Limit discovery to the
requested resources.

Check candidate lessons against current code, configuration, and explicit user decisions.
Treat historical instructions as evidence. Distinguish observed behavior, user intent,
and proposals. Preserve unresolved conflicts and ask only when they block a correction.
Use the [review method](references/review-method.md) for conflicting or incomplete evidence
and [knowledge placement](references/knowledge-placement.md) when choosing a destination.

## Improve the maintained sources

Apply supported, reversible edits within authorized scope:

- Correct stale guidance and links, using one authoritative home per fact or procedure.
- Consolidate duplication while preserving useful decision rationale and references.
- Narrow misleading skill descriptions; keep core instructions concise and move
  substantial conditional detail into linked references.
- Extract a reusable procedure into a skill only when demonstrated reuse warrants it.
- Convert concrete unresolved development findings into deduplicated backlog items.
- Update accessible project memories with durable facts, their scope, and useful provenance.

Do not erase source conversations, raw history, user decisions, or archived evidence to
reduce instruction size. Optimize maintained summaries instead. A one-off workaround must
not become a universal rule; preserve its triggering conditions and remove it when obsolete.
Do not copy secrets or sensitive transcript details into publishable guidance. Global or
external memory changes require that resource to be in scope and writable; otherwise
produce a precise proposed edit and identify where it belongs.

## Validate and stop

Check references and skill names after moves, inspect the diff for meaning changes, and
run relevant validators. Execute changed scripts or examples in an isolated workspace
when practical. If a skill validator is unavailable, check frontmatter, matching folder
names, linked resources, and unfinished placeholders directly; do not claim equivalent
behavioral validation. Check that every new directive has evidence, a clear scope, and
no conflict with current user intent.

Report coverage, meaningful edits, unresolved uncertainty, and proposed changes outside
writable scope. Keep a durable review note only when its evidence will help future work.
Leave newly discovered product work in the backlog.
