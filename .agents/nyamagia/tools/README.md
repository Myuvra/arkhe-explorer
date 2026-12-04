# Nyamagia local runtime

The optional runtime in this directory performs local structural bookkeeping for
an adopted Nyamagia tree. It does not call a language model, execute a spell,
authenticate a human decision, publish changes or write Git history.

Run it from the exact Git repository root with Python 3:

```powershell
python .agents/nyamagia/tools/nyamagia.py --repo . doctor
```

## Read-only inspection

```powershell
# Structural integrity and accepted-contract drift
python .agents/nyamagia/tools/nyamagia.py --repo . doctor

# Pending proposals
python .agents/nyamagia/tools/nyamagia.py --repo . pending

# Declared relationships (not a host permission graph)
python .agents/nyamagia/tools/nyamagia.py --repo . graph --focus SP-GERMINIA --depth 2

# Display one active spell contract; this does not execute it
python .agents/nyamagia/tools/nyamagia.py --repo . spell germinia

# Review exact proposed bytes, consequences and consent digest
python .agents/nyamagia/tools/nyamagia.py --repo . review --id P-EXAMPLE
```

Use `--format text` or `--format json` before the subcommand where supported.

## Work-unit records

`begin` captures a worktree baseline for one bounded unit. `report` compares its
current effects with that baseline. `finish` records the declared reconciliation
using a repository-relative JSON notes file. These records describe observed
work; they do not authorize it.

```powershell
python .agents/nyamagia/tools/nyamagia.py --repo . begin --label example --intent "Describe the bounded outcome"
python .agents/nyamagia/tools/nyamagia.py --repo . report --run RUN-ID
python .agents/nyamagia/tools/nyamagia.py --repo . finish --run RUN-ID --notes path/to/notes.json
```

## Contract proposals

`propose` converts a repository-relative proposal specification into inert
pending data. `reconcile` additionally preserves accepted, observed and proposed
states when active contracts already drift. Both produce a digest for exact
review.

```powershell
python .agents/nyamagia/tools/nyamagia.py --repo . propose --spec path/to/spec.json
python .agents/nyamagia/tools/nyamagia.py --repo . reconcile --spec path/to/spec.json
python .agents/nyamagia/tools/nyamagia.py --repo . review --id P-EXAMPLE
```

Only an explicit decision about the reviewed digest permits `apply`:

```powershell
python .agents/nyamagia/tools/nyamagia.py --repo . apply --id P-EXAMPLE --accept DIGEST --by NAME --evidence "Decision source"
```

`withdraw` preserves a refused proposal as history. `recover` inspects an
interrupted transaction and requires its reviewed journal digest before any
restoration.

## Integrity limits

The accepted baseline stores exact enrolled bytes and scopes. Hashes reveal
drift; they do not establish semantic truth, informed agreement or host
enforcement. Never reset the baseline merely to hide a difference. Use a reviewed
proposal or reconciliation and preserve unresolved context.
