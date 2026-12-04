---
id: SP-SATURIA
kind: spell
maturity: seed
version: 0.1.0
---

# Saturia — repeat Germinia to a bounded fixed point

**Etymology.** `Saturia` is an authored Nyamagia name built from Spanish
*saturación* and the recurring `-ia` ending. It names a finite search whose
declared frontier is saturated when another complete pass adds no
decision-relevant evidence, lead, candidate or material revision. No historical
Latin inflection or claim of universal exhaustiveness is intended.

## Invocation and context

Invoke `saturia — <bounded area, evidence snapshot and total budget>` when the
human wants Germinia to keep searching rather than stop after its first useful
seed. Natural-language aliases include `germinia exhaustiva`, `germinia en loop`
and `germinia hasta punto fijo`; they route to Saturia and do not change its
authority.

Saturia is an outer spell that invokes bounded Germinia passes. It is not
unrestricted self-recursion. It is useful for repository prospection, a closed
roadmap corpus or another finite evidence set where a new finding may expose a
new source worth checking. Ordinary Germinia remains the smaller path when one
pass is enough.

Before starting, declare:

- the included areas, batches or corpus and its snapshot;
- the initial frontier of questions and sources;
- one shared finite budget for all inner calls; and
- what counts as a decision-relevant delta.

Unless the human chooses another bound, reuse the prospection default across the
whole Saturia run: at most three passes and twelve distinct evidence sources in
total. Inner calls do not reset that budget.

## One pass and the frontier

1. Select the next unvisited frontier item and invoke the appropriate Germinia
   form with only the scope and authority already available to Saturia.
2. Normalize each result as an existing equivalent, correction, candidate,
   unresolved lead, explicit rejection or no finding. Preserve its source and
   the decision it could change.
3. Deduplicate by question, source and proposed target. Re-reading the same
   evidence or renaming the same candidate is not progress.
4. Add a new frontier item only when it identifies previously unexamined
   evidence and explains what conclusion that evidence could change. A proposal
   produced by an earlier pass is an output, not evidence for a later pass.
5. Compute the pass delta: new evidence-bearing sources, new decision-relevant
   leads, non-equivalent candidates, or material revisions justified by new
   evidence. Continue only when the delta is non-zero, the frontier remains
   non-empty and budget remains.

Independent questions may be delegated when the environment supports it. All
participants share the same frontier, deduplication ledger and total budget.
Sequential passes must not be presented as independent bearings.

## Termination states

- **Saturated:** the declared scope is covered, the frontier is empty and one
  complete final pass produced a zero delta. Report only that no further useful
  candidate was found within the named scope and snapshot.
- **Partial — budget:** time, sources, passes or context reached the declared
  bound while a frontier remains. Preserve the exact resume item; do not claim
  saturation.
- **Blocked:** a required source, capability or material decision is missing.
  Name it and why it matters.
- **Stopped:** the human ends or narrows the run. Preserve completed evidence and
  remaining frontier without treating the stop as a finding.

A later repository change, newly available source or explicit scope expansion is
new evidence and may start another work unit. Repetition alone does not reopen a
saturated run.

## Output, authority and closure

Return the scope and snapshot, total budget and consumption, passes performed,
sources examined, deduplicated findings and rejections, pending proposals,
termination state and an exact resume item when partial.

Saturia may prepare or revise pending Germinia proposals under Evolution. It
never activates them, promotes their maturity or turns its own drafts into
evidence. Nested passes share one outward-facing reconciliation; Concordia must
not harvest each inner pass again. Human fatigue, silence, elapsed iterations or
budget exhaustion never count as approval or proof that nothing exists.

This contract is an experimental design requested before an observed execution.
Its first real use should record whether the delta rule terminates, whether the
budget is practical and which false-positive frontier items appeared.

**Dependencies:** [Germinia](germinia.md),
[Germinia prospección](../workflows/prospeccion.md),
[Evolution](../contracts/evolution.md),
[Concordia](concordia.md),
[Crecer el grafo no es crecer](../teselas/graph-growth-limit.md), and
[Loops no-muertos](../teselas/undead-loops.md).

