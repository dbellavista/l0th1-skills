---
name: plan-model-work
description: "Plan development work as dependency-aware work packages with model assignments, durable recovery checkpoints, bounded coordination, and strongest-model reviews. Use when creating or revising an implementation plan and its execution workflow, including subscription quota constraints; scale structure to the task."
---

# Plan work across models

Produce an executable plan that balances quality, model cost, and coordination overhead.
Planning alone does not start implementation, launch agents, or authorize Git mutations.
When execution is requested, carry the plan's dependencies, review gates, commits, and
user-selected pause policy through execution.

## Establish the execution contract

Inspect applicable project instructions, relevant code and tests, the current branch,
working-tree changes, and existing planning conventions. Resolve architectural choices
that materially affect scope, interfaces, compatibility, or verification. Record useful
assumptions instead of asking about routine implementation details.

Before finalizing the plan, ask for these choices unless already answered in the session:

- **Pause policy:** after every work package, after every reviewed milestone, only for
  problems or decisions requiring user input, or a custom checkpoint policy. Recommend
  milestone pauses for substantial work and problems-only pauses for small, clear tasks.
- **Branch policy:** use the current branch (name it), or another branch. For another
  branch, clarify whether to use an existing branch or create one; propose a name and base.
- **Review model:** the default is the strongest available review-capable model. Name it.
  When it costs more than the implementation models, ask the user to approve it or to pick
  a lesser model to save tokens. State the tradeoff: a lesser model costs less, but it can
  miss concurrency, shared-state, and safety-guardrail defects. Use the strongest model
  until the user answers. Ask once for the whole plan, not at each gate.

Ask these together with unresolved architecture questions where practical. Continue
independent investigation while answers are pending. Do not treat silence as a branch
choice or permission to cross a requested pause. Honor choices already given without
asking again. A plan can remain provisional while these required answers are pending.

Determine which exact model identifiers and agent-routing tools are available. Use runtime
capabilities, project configuration, or the user's model roster. If unavailable, ask for
the roster and use explicitly provisional assignments until it is known. Distinguish
planned assignments from models that can actually be launched in this environment.

Record the funding mode (subscription, API, or unknown), shared quota pools, telemetry
availability, concurrency, and coordinator budget. Infer these from available evidence;
ask only when a missing choice materially affects execution or cost. Never silently
enable paid overages or change billing mode. For subscription execution, quota uncertainty,
or costly coordination, read [quota and recovery guidance](references/quota-and-recovery.md).

## Choose the useful amount of structure

Every plan has at least one work package (WP). Split when work has separate acceptance
criteria, different model needs, a meaningful dependency, or a useful commit boundary.
Keep packages cohesive and independently verifiable; avoid tiny packages created merely
to increase parallelism. An investigative WP may deliver a decision or findings document.

Use milestones only when they provide meaningful integration, risk, or user checkpoints:
for example, settling a public interface before implementing its consumers, or validating
a migration before switching traffic. Several WPs do not automatically need milestones.
For a small task, use one or a few WPs followed by one final review gate.

For every WP, specify:

- Stable ID, outcome, scope or owned files/interfaces, and acceptance criteria.
- Dependencies by WP ID, or explicitly `none`; include required review gates.
- One exact executor model and a short reason for the assignment.
- Relevant verification and a cohesive commit boundary or proposed commit subject.
- Milestone membership when milestones are useful.
- Durable checkpoint location and a bounded next step when interruption recovery matters.

Dependencies must form an acyclic graph. Identify the critical path and parallel-ready
packages only when useful. Consumers depend on a reviewed milestone when their work
requires its accepted contract. Parallel WPs need disjoint ownership or an explicit
integration strategy; coordinate commits so agents do not stage each other's changes.

## Assign models and workers

Choose the least costly available model that can reliably meet each WP's acceptance
criteria. Weigh reasoning depth, context size, tool access, and the cost of rework.
Use a stronger reasoning model for ambiguous architecture or high-impact changes.
If complexity exceeds the assignment, revise it and record why. Ask for a decision
when the required model is unavailable or reassignment exceeds the agreed budget.

Assign modest WPs that use the same files, interfaces, or findings to one suitable
worker in sequence. Dispatch independent WPs to separate agents when the time saved,
distinct expertise, or relief from context limits justifies the tokens spent briefing
workers and integrating results. Record the grouping and order. Each WP keeps its own
dependencies, verification, commit, and pause point.

Limit a group by session size, not by WP count. A long session re-reads its whole context
on every call, and compaction keeps stale detail. End the group at the next WP boundary
when the worker's context passes about 150k tokens or after a compaction. Start the next
worker fresh from its WP contract, the last checkpoint, and the accepted artifacts. Treat
150k as a starting value and tune it with the per-WP records that execution keeps.

Include quota headroom and restart cost in routing decisions. Multiple agents or models
may consume the same subscription pool; parallelism improves latency, not the allowance.
Default to one active executor per shared pool when headroom is unknown. Increase only
with evidence and within the execution contract. Preserve the assigned review gate when
quota is low; defer it instead of silently weakening it.

## Plan execution and review

Assign the approved review model to every milestone, or to one final review for a plan
without milestones. Without an answer, or when the user approves it, this is the strongest
available review-capable model. Prefer a fresh reviewer context. Review the
integrated change against the base commit, dependencies, and acceptance criteria.
Turn each actionable in-scope finding into a fix WP, then re-review the combined fixes.
Pause if the same blocker survives two fix-and-review cycles without meaningful progress.

Brief the reviewer with the goal, the risks, and the code. Do not list the checks that the
implementation already makes: a reviewer that gets that list tends to confirm it. Ask for
two things in every review: destructive or silent effects (what the change can write,
overwrite, delete, or skip without an error), and behavior changes in existing callers
(for example, how they handle a new exception or validation). If the project has a
security review (a skill or a pull-request scanner), run it with the correctness review.
The two find different defects. If a guard needs a second fix for the same kind of bypass,
change the approach (for example, compare by identity, not by name).

Plan one verified commit per WP, including investigations and fixes. At a per-WP pause,
stop after the commit and before the next WP or review. At a milestone pause, finish
review and required fixes first. With no milestones, the final review is that checkpoint.

Set a coordinator budget per activation. Prefer an enforceable runtime cap. Otherwise
default to a soft limit of three scheduling decisions, batching ready work and results.
Reserve capacity for verification, review, and checkpoints. Record who owns each active
WP and where a replacement worker can find its last verified step and partial changes.

When executing or resuming an approved plan, follow the
[execution workflow](references/execution.md) for dispatch, checkpoints, commits,
review findings, and user handoffs.

## Write compactly and draw in Mermaid

- Write in simplified technical English, aiming for about 80% conformance with ASD-STE100.
  This is a target, not an audit. Use short sentences (about 20 words), one idea each, the
  active voice, the simple present tense, imperative steps, and one term per concept. Remove
  filler and synonyms. Technical names, identifiers, metrics, and quoted commands are exempt.
  Keep frozen historical records, quoted sources, and public text in their existing style.
- Draw diagrams and charts as fenced `mermaid` blocks (flowchart, sequence, state, gantt,
  pie, `xychart-beta`). Obsidian and Outline render them, and diffs stay readable. Add a
  one-line caption that defines every label. Use an image only when Mermaid cannot show
  the data (for example ROC curves, distributions, heatmaps, or many points). Link the
  script and data that produced the image.
- Keep every chart narrow enough for a phone or a narrow editor pane. Start each `xychart-beta`
  block with the init directive `%%{init: {"xyChart": {"width": 400, "height": 260}}}%%`; never
  set a width above 400. Use at most 8 categories on the x-axis and labels of at most 12
  characters. Draw flowcharts top-down (`flowchart TD`) with at most 3 nodes side by side and
  short node labels. Use at most 6 slices in a `pie` chart.

## Deliver and maintain the plan

Use the project's planning location and format; otherwise use a concise Markdown plan.
Use the [plan template](references/plan-template.md) when helpful. Omit unused sections.
Before delivery, check that each WP can start from its listed dependencies, has a
suitable worker and a verifiable outcome, and reaches the required review gate.
Mark pending choices and manual handoffs explicitly. During execution, keep status,
verification evidence, findings, and commit hashes current.
