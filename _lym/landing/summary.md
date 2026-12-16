# Name `lym beam start` when adopt or create leaves a beam's orch down

Making a self-driven beam from an orch session took `lym beam create`, `lym adopt` and `lym beam start`.
No verb said the orch stayed down after the second step: an orch session passes `--no-orch` to adopt by default, so only the dobby started.
The operator found the missing orch by seeing none for the project.
`lym adopt` and `lym beam create` now name the next step whenever they leave a beam without its orch.

A one-step self-driven choice on `lym beam create` is not part of this change.

## What changes

- `lym adopt` names `lym beam start <subject>` for each subject whose orch it left down.
  A beam carries it in its `way_forward`; the prime carries it in the new `prime_beam_way_forward` field, naming `lym beam start root`.
  It is set only when the call passed `--no-orch` and the beam steps did not fail; a failed step keeps its existing warning.
- A beam whose landing holds it gets no beam steps, so its `way_forward` now also names `lym beam start <slug>`, which starts the orch alone.
- `lym beam create` extends its `way_forward` after the `lym batten status` clause:
  - A root-driven beam is told to run `lym adopt <slug>` once the run has brought the beam up, then `lym beam start <slug>`.
    `lym beam start` refuses a root-driven beam, so the order matters.
  - A self-driven beam whose run is live, whose pair exists and whose orch is down is told `lym beam start <slug>`.
  - A beam with no pair yet, or whose pair lacks the beam mark, names no start, since it has no orch to be down.
- The `lym adopt` and `lym beam create` help text, the `internal/adoptcli` and `internal/beamcli` package documentation and `docs/overview.md` describe the new text.
- The help text of both verbs is also trimmed, and the removals are not part of the feature:
  - `lym adopt` drops "with its output on this terminal" and "Nothing is detached and no record is written".
  - `lym beam create` drops "The entry's title, brief and labels are board writing, so the verb makes no entry",
    "It is recorded in the run's seed" and "once its landing and run watch are settled".
  - `lym beam create` changes "starts the beam's dobby and orch" to "starts a self-driven beam's dobby and orch",
    which narrows the claim to match the root-driven case.

## Design decisions

- The orch is checked live before naming the start (`OrchLive` in `internal/adoptcli`, `OrchDown` in `internal/beamcli`), rather than inferring "down" from `--no-orch` alone.
  An orch that was already running stays unmentioned.
- When liveness cannot be read, both verbs still name `lym beam start <slug>` and quote the read error.
  The start is safe on a live orch, since it starts the orch only when it is down.
- `beamOrchDown` in `internal/beamcli/orchview.go` reuses `orchcli.OrchLive`, the check `lym beam status` uses.

## Check by hand

The tests fake every seam; none ran against a real hub.
Not run: `lym beam create` then `lym adopt --no-orch` then `lym beam start` on a real project, to read the three envelopes.

## Merge danger

**Door:** two-way
**Blast radius:** orch
