# Keep Jupyter notebook outputs out of a change

A Jupyter notebook an agent edits is now committed lean, with no output and no execution count in any code cell.
Every other notebook stays as it is, even one the agent reads.
Outputs checked into git are clutter, and in a Python repository with plotting notebooks they run to gigabytes of figures.

## What changes

- **`internal/notebooklint`** (new) judges and strips only the `.ipynb` files a change adds or changes.
  - `LintCommitRange(worktree, base)` reads HEAD and returns a finding for each changed notebook that still holds outputs or execution counts there, or that is not a notebook's JSON.
  - `StripChanged(worktree, base)` empties every code cell's `outputs` and nulls its `execution_count` in each notebook the working tree changes against the base.
    It covers committed and uncommitted changes and untracked files.
    It rewrites only a notebook that held something, as nbformat writes one: keys sorted, one-space indent, closing newline, number text kept.
    A lean notebook keeps its bytes.
    A changed file that is not a notebook's JSON fails the call before anything is rewritten.
- **The round and darn verify gate** (`loomshed.NewVerifyGate`, when told a merge base) runs the notebook lint after the headroom lint, before the comment lint and any test.
  A finding fails the arrival with each notebook and the way forward `lym loom strip-notebooks --base <merge base>`, then re-step.
  A notebook the branch did not touch is never judged, whatever it holds.
- **`lym loom strip-notebooks [--base <commit>]`** (new, lightweight wiring) runs `StripChanged` and lists the cleared notebooks under `stripped`.
  It commits nothing.
- **A shipped agents-file entry, `lym-notebooks`,** tells every session three things.
  It changes a notebook only when its task names that notebook for editing.
  It reads a notebook's cells, never its outputs.
  It clears a changed notebook with the verb before committing it.
- Docs: the overview's module table and loom verb list, the `loomshed` package doc, and the self-check parity pairs in `pattern/PATTERN-gate-slot.md`.

## Design decisions

- The clear runs through a verb the writer, or the cold fixer acting on the gate's finding, calls before committing.
  The gate does not rewrite and commit notebooks itself: a verify gate stays read-only over the committed tree.
- The lint judges only the branch's own changes from the merge base.
  That is what keeps every other notebook untouched, someone else's above all.
  A run changes no notebook its task does not name, and the agents-file entry states that rule.
- Clearing means outputs and execution counts, as `jupyter nbconvert --clear-output` does.
  Cell metadata is kept.
- No `notebooks` lint step for `gate.gates.<key>.lints` was added.
  The row verify gate is the check every writer and fixer handoff passes, and a key-level step would need its own config validation and failure-report wording.
- Bound: a notebook git holds in a layout other than nbformat's is reformatted whole the first time it is stripped.

## Tests

- `internal/notebooklint`: a tier0 table test of the strip of one notebook's text.
  Its rows cover outputs and counts, a count alone, a lean notebook kept byte for byte, another layout rewritten as nbformat writes it, a markdown-only notebook, and text that is not JSON.
  A tier1 walk over a real repository covers the lint and the strip.
  It checks the changed notebooks named, a notebook the base held with outputs left alone, a broken notebook refusing the strip with nothing rewritten, and untracked and committed notebooks cleared.
- `loomshed`'s round scenario gains a step.
  A changed notebook fails both forms before any command runs, a notebook from the base with outputs goes unnamed, and the lean commit passes.
- Row additions in the lightweight-wiring table and the pinned shipped heddle entries.

## Merge danger

**Door:** two-way
**Blast radius:** loomshed
