# Strip the outputs of Jupyter notebooks a change edits

The round and darn verify gate now refuses a Jupyter notebook the branch changed that holds outputs or execution counts in a code cell, and a new verb clears them.
Outputs checked into git are clutter, and figures can run a repository's history to gigabytes.
A notebook the branch leaves alone is never rewritten or judged, whatever it holds.
Code cannot tell a notebook the work was asked to edit from one changed by accident: every changed notebook is linted and stripped.
Limiting edits to the notebooks the work names is guidance to agents in the shipped entry below, not enforced.

## What changes

- New package `internal/notebooklint`:
  - `LintCommitRange` finds each `.ipynb` file the commits from a base to HEAD add or change, and reports each that holds outputs or execution counts, is no notebook's JSON, or is older than nbformat 4.
    It reads the file at HEAD with the repository's filters applied, so a notebook stored through git LFS is read smudged.
  - `StripChanged` clears every code cell's outputs and execution count in each notebook the working tree changes against a base, committed, uncommitted and untracked alike.
    It rewrites only a notebook that held any; a clean one keeps its bytes.
    A notebook it cannot read fails the call before any notebook is rewritten.
- New verb `lym loom strip-notebooks [--base <commit>]` runs `StripChanged` and lists the notebooks it cleared; it commits nothing.
- The round and darn verify gate in `internal/loomshed` runs the notebook lint after the headroom lint and before the comment lint, from the same merge base.
  A finding fails the gate before any test runs, names each notebook, and gives the `strip-notebooks --base` call as the way forward.
  With no merge base the lint is skipped, as the other lints are.
- A new shipped agents-file entry, `lym-notebooks`, tells agents to edit a notebook only when the work asked for that notebook to be edited, to read code and markdown cells rather than outputs, and to run the strip verb before committing a notebook they changed.
- `gitrepo.Repo.FilteredFileAt` reads a file at a revision through `git cat-file --filters`.
- `contracts/specs/shed-recipe-spec.md`, `docs/overview.md`, `pattern/PATTERN-gate-slot.md` and the gate doc comments describe the new lint.

## Design decisions

- The lint reads HEAD, never the working tree, because the gate verifies the committed tree.
  The strip reads the working tree, because it prepares the next commit.
- A stripped notebook is written as nbformat writes one: sorted keys, one space of indent, closing newline, number text kept, no HTML escaping.
  A notebook git holds in another layout is reformatted whole the first time it is stripped, which shows as a large one-off diff.
- An nbformat 3 notebook is refused rather than stripped, since its cells sit under `worksheets`, which the package does not read.
- The lint has no self-check verb of its own; `strip-notebooks` is its fixer and runs the same check.

## To check by hand

- Run `lym loom strip-notebooks` on a real notebook with figures and confirm the diff removes only outputs and execution counts.
- Confirm that a notebook committed by someone else, in a branch that does not touch it, is neither flagged nor rewritten.

## Merge danger

**Door:** two-way
**Blast radius:** loomshed

The notebook lint sits in front of every test run of the verify gate, so a wrong finding blocks every round and darn run.
The change also reaches the shipped agents-file entry in `heddleengine`, the verb wiring in `loomcli` and `gitrepo.Repo`.
