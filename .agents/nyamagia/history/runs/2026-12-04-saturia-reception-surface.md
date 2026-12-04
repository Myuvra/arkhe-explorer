# Saturia run — Nyamagia reception and discovery surface

**Date:** 2026-12-04 (`America/Buenos_Aires`)  
**Termination:** `partial — budget`  
**Execution mode:** sequential passes; no independent agents participated  
**Accepted-baseline snapshot:** `bbaa393b646c6ac9acd3d60e4b2b26537811ba2a87de1cf9a3afe0109ae53de2`

## Scope and budget

The bounded scope was Nyamagia installation, activation and discoverability in
the `browser` repository. `node_modules`, generated transaction state and a
repository-wide Markdown audit were excluded.

The default budget was used completely: three passes and twelve distinct
evidence sources. Inner checks reused that evidence and did not reset the budget.

Evidence sources counted for this run:

1. `.agents/nyamagia/spells/saturia.md`
2. `.agents/nyamagia/spells/germinia.md`
3. `.agents/nyamagia/workflows/prospeccion.md`
4. `.agents/nyamagia/contracts/evolution.md`
5. `.agents/nyamagia/INDEX.md`
6. `.agents/nyamagia/workflows/adoption.md`
7. `.agents/nyamagia/registry.json`
8. `AGENTS.md`
9. received `nyamagia-seed-0.5.4/manifest.json`
10. received `nyamagia-seed-0.5.4/SCRUB-LEDGER.md`
11. received `nyamagia-seed-0.5.4/NOTICE.md`
12. `.agents/nyamagia/tools/nyamagia.py`, including its actual CLI help

## Passes and deltas

### Pass 1 — activation and entry paths

Saturia was invocable through the active runtime. All 232 active registry nodes
resolved to files. The bounded entry-link check found six missing targets:
`LICENSE`, `NOTICE.md`, `narrative/MANIFESTO.es-AR.md` from two sources,
`SPELLBOOK.md`, and `tools/README.md`.

**Delta:** six concrete broken references and a frontier question about whether
each target was deliberately excluded or incompletely received.

### Pass 2 — provenance classification

The scrub ledger established that the personal manifesto was deliberately
excluded and must not be reconstructed. The manifest declared LICENSE and
NOTICE as received distribution files. The active index promised a spellbook and
runtime guide that were neither packaged nor listed as exclusions.

The smallest reusable response was a corrective proposal rather than another
spell: preserve the received legal bytes, route personal narrative to the local
identity, and supply the two promised discovery documents.

**Delta:** pending proposal `P-4ee6ff1dea414036`, digest
`f03a4275e040aaa33362ded9b52d35453893389d3ad85a018388aa210756db63`.

Its virtual target state was verified with zero broken links in the bounded
entry surface, a valid 269-node/17-edge registry, and exact received LICENSE and
NOTICE bytes.

### Pass 3 — exact review

The active `review` command failed while emitting a current proposal containing
Unicode `ō` through the Windows legacy `charmap` stream. This was distinct from
an operator error in the first virtual-registry script, which imported the
registry function from the wrong module and was corrected without becoming a
framework finding.

A localized stdout/stderr UTF-8 configuration was drafted. The exact draft
runtime reviewed the Unicode-bearing proposal with exit code 0, UTF-8 decoding
and no stderr.

**Delta:** pending proposal `P-218d7c1231c543ff`, digest
`e03aed606e0adeb252540bd2f7a711421fc47463d461019bb4e1c507da4fa9fa`.

## Deduplication, rejections and limits

- The absent personal manifesto is not a candidate for restoration; its absence
  is an intentional privacy and identity boundary.
- No installation spell was proposed. Existing adoption, Germinia and runtime
  proposal semantics are sufficient for the observed correction.
- The received NOTICE remains byte-preserved even though some of its own links
  describe the distribution layout rather than the installed layout.
- The operator's incorrect validation import was not attributed to Nyamagia.
- The run did not claim a repository-wide documentation audit or universal
  absence of other candidates.

## Closure and resume point

The delta rule behaved usefully, but a new runtime defect appeared on the final
allowed pass. Therefore this run cannot claim saturation.

Exact resume item:

1. Receive decisions for `P-4ee6ff1dea414036` and `P-218d7c1231c543ff`.
2. If their exact reviewed bytes are applied, start a new bounded run at the new
   accepted baseline.
3. Re-run the entry-link check and the active Unicode-bearing `review` command.
4. Declare `saturated` only if the frontier is empty and that complete pass has
   zero decision-relevant delta.

The default budget was adequate to expose and prepare both corrections, but not
to prove saturation after a defect discovered on the last pass. A future run
should retain the same limit and use the resume item rather than silently adding
a fourth pass.
