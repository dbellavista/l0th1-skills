# Execute the approved plan

## Bound coordination and preserve progress

Keep the coordinator focused on ready-package selection, dispatch, result validation,
integration, and review gates. Give workers only their WP contract, relevant paths, and
accepted dependency artifacts. Request compact completion records with evidence links;
avoid importing full transcripts or repeating worker investigation and verification.

Use completion/blocker notifications or runtime waits when available. Do not spend model
turns repeatedly polling unchanged agents. With no event mechanism, use bounded status
checks and back off, or record a handoff for the next explicit activation; do not promise
automatic resumption. Batch independent dispatch and bookkeeping decisions.

Set a concrete per-activation coordinator budget and say how it is enforced. Prefer a
runtime-enforced token/turn/cost cap when supported, leaving checkpoint headroom. Otherwise
use a soft default of at most three scheduling decisions per activation (dispatch a ready
batch, handle a result batch, or advance a gate), then persist state and wait or hand off.
Do not count progress narration as useful scheduling. This bounds activity, not exact
tokens; include input, output, reasoning, and repeated context in any measured token budget.
Keep review/implementation budgets separate and state whether runtime accounting includes
children. Exhausting a budget requires a recovery checkpoint, not a completion claim.

Each worker writes a compact checkpoint after a meaningful verified substep and before
expensive operations, handoffs, or context loss. Keep one owned record per active WP and
one coordinator-owned execution index. Record partial edits and failed or unrun checks;
an interrupted WP remains incomplete until its acceptance checks and commit succeed.
Checkpoint writes within a WP do not require additional Git commits.

Keep sessions short. A worker follows the size limit in the skill: it finishes the current
WP, writes its checkpoint, and stops. At a milestone boundary, after review closes, the
coordinator restarts from the execution index when its context is large (about 150k tokens)
or it has compacted. Do not carry a long coordinator session across milestones or days.

Record per WP, when the runtime exposes it: context size at start and at commit, whether
verification passed on the first try, and review findings by severity. Add the session ID.
A hook or status-line script can write context size at no model cost. Use these records
to tune the size limit.

On quota pressure, stop new dispatch into the affected pool and checkpoint in-flight work
where possible. A hard cutoff may prevent a final write, so never rely on a shutdown
summary alone. On resumption, reconcile saved state against Git and actual artifacts,
check whether old workers still run, and continue the next incomplete step without
replaying the conversation. Follow the reference for quota observations, drain thresholds,
and recovery fields. Quota/budget handoffs supplement the chosen pause policy; they never
waive a requested user pause or authorize extra spending.

## Gate delivery on review and fixes

Each milestone requires code review by the plan's review model: the strongest available
review-capable model unless the user chose a lesser one. Plans without milestones require
the same review at the end. Prefer a fresh reviewer
context, even when the reviewer uses the same model as the implementer. Review the
integrated change against the base commit and acceptance criteria, including dependency
boundaries, regressions, and relevant verification evidence. Brief the reviewer as the
skill says: goal, risks, and code, not the implementer's checklist. Include destructive or
silent effects, and behavior changes in existing callers. Where the project has a security
review or a pull-request scanner, run it before delivery and treat its findings like the
reviewer's.

The reviewer returns findings with severity, affected locations, evidence or reproduction,
and a concrete completion criterion. A clean review is valid; do not manufacture fixes.
Turn every actionable in-scope finding into a fix WP with its own ID, dependencies,
executor model, verification, and commit boundary. Link it to the finding and review gate.
Record out-of-scope suggestions separately; do not quietly expand the task to implement them.

Fix WPs inherit the same execution, pause, verification, and commit rules as original WPs.
Re-review their combined result with the strongest review model, including regressions
introduced by fixes. A milestone closes only when its acceptance criteria pass and its
required findings are resolved. Any user-authorized deferral must be recorded with its
remaining risk; unresolved blockers keep the gate open.

Plan `implement -> verify -> commit -> review -> fix WPs -> verify/commit -> re-review`.
Do not pre-invent fix packages before findings exist. If the same blocker survives two
fix-and-review cycles without meaningful progress, pause with the evidence and a proposed
change of approach. This is a problem pause even under problems-only execution.

## Commit and pause semantics during execution

On execution, establish the chosen branch before implementation and record its base
commit. Preserve unrelated working-tree changes. A branch-switch conflict requires a
decision; do not automatically stash, discard, or transplant user changes.

Each completed WP, including every fix WP, gets a separate cohesive commit after its
acceptance checks pass. Follow project commit conventions, stage only that WP's changes,
and record the commit hash and actual verification in the plan. A documentation or
investigation WP commits its durable deliverable. Do not create empty commits or mark a
WP complete without its required artifact and commit; revise an unnecessary package or
record a blocked commit instead. Do not amend or squash package commits unless requested.

Keep `implemented/committed` distinct from `reviewed/accepted`. At a per-WP pause, stop
after verification and commit, before starting another WP or review; name the next action.
At a per-milestone pause, complete review, fix packages, and re-review before handing
control back. Without milestones, the final review is that checkpoint. Problems-only
execution continues through ordinary fix packages within scope.

A requested pause is a real handoff: report completed IDs, commits, verification,
findings, and the next ready action, then wait for the user to resume. In parallel
execution, drain in-flight work to safe checkpoints and launch nothing beyond the pause.
All policies still pause for blocking decisions, unavailable required models, or scope
changes requiring user input. Progress updates alone are not pauses.
