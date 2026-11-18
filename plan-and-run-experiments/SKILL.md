---
name: plan-and-run-experiments
description: "Design, execute, and review reproducible experiments with explicit model routing, defined terminology, frozen protocols, and evidence-backed decisions. Use for experiment planning, comparisons, and substantive result reviews."
---

# Plan and run experiments

Use existing project records for benchmarks, ablations, and dataset or model comparisons.
A small experiment can use one [experiment record](references/experiment-template.md).
Respect the authorized scope for runs, spending, and external calls. Apply branch and commit
checkpoints only when requested or required by the project.

## Establish the question and glossary

Inspect prior results, artifacts, and resource limits. Record the hypothesis, alternatives,
intended decision, and evidence that would change it. Distinguish facts from assumptions.
Keep the versioned protocol, glossary, run evidence, results, and decision linked.

Define every experiment code, alias, acronym, abbreviation, metric, and symbol before first
use, including in filenames, captions, tables, and handoffs. An inline glossary suffices.
Give each term its scope and operational meaning. Map aliases to exact artifact versions,
splits, configurations, or model IDs. For metrics, define units, scale, direction,
denominator, aggregation, and decision thresholds as applicable. Distinguish the unit of
observation from the independent unit of replication.

Link or expand definitions in standalone exports. Check inherited terms before relying
on them. Preserve frozen records, annotate unresolved meanings, and withhold conclusions
that depend on them. Keep codes stable and resolve conflicting definitions before comparison.

## Route work by phase

Resolve exact available model identifiers from the runtime or user-supplied roster;
record planned and actual assignments. Provider names are not capability rankings.

1. **Evidence collection:** assign bounded artifact queries, schema inspection, baseline
   retrieval, and mechanical glossary audits to an economical suitable model. Require
   source references, uncertainties, and missing inputs.
2. **Protocol design:** use a strong reasoning model for hypotheses, comparison design,
   confounders, interpretation criteria, and resource tradeoffs.
3. **Execution:** use economical suitable models for bounded implementation, validation,
   authorized dispatch, and monitoring. Each task needs inputs, dependencies, owned
   artifacts, limits, expected outputs, checks, and escalation conditions.
4. **Review and interpretation:** use a strong review-capable model to assess protocol
   adherence, terminology, evidence quality, uncertainty, and the resulting decision.
   Prefer an independent context for a consequential review when available.

Use supported delegation or switching only within authorization. If routing is unavailable,
disclose that limitation, keep phases explicit, and record a handoff without claiming
another model performed the work. Never call a provider API merely to simulate routing.
Review does not add a human approval gate to already-authorized work.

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

## Specify and review the protocol

Before dispatch, record baselines and interventions; comparison conditions and controlled
variables; dataset provenance, versions and splits; leakage controls; exclusions; metrics;
replication/seeds and uncertainty analysis; resource budget; stopping and cancellation
rules; and acceptance/decision criteria. Explain paired versus unpaired comparisons and
the independent replication unit when relevant. Mark inapplicable fields with a reason.

Separate exploratory analysis from confirmatory claims. For confirmatory work, define
primary outcomes, thresholds, and relevant multiple-comparison handling before observing
outcomes. Choose sample size or precision goals appropriate to the decision; do not treat
many correlated samples as independent replications. Record remaining limitations.

Review the protocol and glossary before execution. Version the accepted protocol so later
changes remain visible. Do not silently change hypotheses, conditions, metrics, exclusions,
or budgets. Escalate changes that affect the intended comparison; document amendments
and whether existing runs remain comparable. Keep exploratory follow-ups distinct.

## Execute, interpret, and close

Dispatch only authorized work. Record run/job identifiers, protocol/configuration versions,
code revision when applicable, data/model versions, seeds, environment, artifact locations,
resource use, status, and deviations as work proceeds. Check constraints before dispatch
and during long runs. Stop at defined limits; report failures and partial results without
quietly rerunning until a favorable outcome appears.

Review results against the original hypothesis and protocol, including failed and excluded
runs, uncertainty, confounders, and glossary completeness. Distinguish observations from
causal claims and generalization. Record accept/revise/stop/inconclusive with its evidence
and consequences. An inconclusive result is valid; propose a bounded next experiment
rather than extending the budget implicitly. Assign concrete review findings as bounded
corrections and re-review affected conclusions. Preserve the original evidence.

Finish with the question, protocol version, model assignments and routing limits, results,
verification coverage, deviations, decision, unresolved terminology, and next action.
Update the project's existing experiment index, decision log, and follow-ups as applicable.
