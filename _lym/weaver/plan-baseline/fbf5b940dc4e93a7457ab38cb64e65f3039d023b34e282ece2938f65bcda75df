# Card 3 — dependency-edge-checks

**Create:**
- `plan:internal/raddleparser#EdgeLeftOut` -> `type EdgeLeftOut struct`
- `plan:internal/raddleparser#InFlightRun` -> `type InFlightRun struct`
- `plan:internal/raddleparser#CheckDependsLanded` -> `const CheckDependsLanded = "depends-landed"`
- `plan:internal/raddleparser#CheckDependsMissing` -> `const CheckDependsMissing = "depends-missing"`
- `plan:internal/raddleparser#checker.missingEdges` -> `func (c *checker) missingEdges() []Finding`

**Edit:**
- `internal/raddleparser#Part`
- `internal/raddleparser#BoardEntry`
- `internal/raddleparser#BoardContext`
- `internal/raddleparser#checker.dependencies`
- `internal/raddleparser#Check`
- `internal/raddleparser#TestCheck`
- `internal/raddleparser#TestCheck_DetailNamesTheWayForward`
- `contracts/stencils/raddle/raddle-template-agent.md`

**Extends:**
- `internal/raddleparser/doc.go`
- `contracts/specs/raddle-proposal-spec.md`

**Uses:**
- `internal/raddleparser#checker.reachable`
- `internal/raddleparser#dependOnGoneEntry`
- `internal/raddleparser#validBoard`

**Intent:**
Add the two dependency checks over the board, and the model fields they read.

Model:
- `Part` gains `EdgesLeftOut []EdgeLeftOut`, json `edges_left_out,omitempty`.
  `EdgeLeftOut` holds `Slug` (json `slug`) and `Reason` (json `reason`): an edge the part leaves out on purpose and why.
  Parse admits the key through the struct's json tags, as it admits every pinned key.
- `BoardEntry` gains `Packages []string`: the package paths a raddle proposal filed the entry with, none for an entry no raddle run filed.
- `BoardContext` gains `InFlight []InFlightRun`: the runs in flight, the run's own entry left out.
  `InFlightRun` holds `Slug` and `Paths`, the repository-relative slash paths the run changed since its merge base with its parent.
  Card 4 fills both fields from the hub; a caller that sets neither sees no new finding from `depends-missing`.

`depends-landed`, in `checker.dependencies`: a `depends_on` that names no part of the proposal fails when it names a board entry that is done, not open,
or a `board_checked` entry gone from the board, which the checks count as landed.
The detail names the slug and the way forward: drop the edge, since the task has landed.
`depends-unknown` keeps its rule, so a gone `board_checked` entry still passes it.
This stops `adopt-redesign`'s edge to a landed task.

`depends-missing`, in `checker.missingEdges`, for each part in proposal order:
- The candidates are each open board task, kind `task`, that is not the run's own entry and not a part's slug, whose `Packages` share a path with the part's packages;
  then each `InFlight` run, not the run's own entry and not a part's slug, holding a changed path whose `path.Dir` equals a package path of the part.
- A candidate passes when the part reaches it: it is in the part's `depends_on`, or in `checker.reachable`'s set for the part, which follows `depends_on` through the other parts.
- It also passes when the part's `edges_left_out` lists its slug with a reason that is not blank.
- Every other candidate gives one finding, once per part and slug, naming the slug and the shared packages.
  The way forward: add the slug to the part's `depends_on`, or list it in `edges_left_out` with the reason the edge is left out, then run `lym loom raddle-propose` again.
This stops the `dep-missing` faults of the fourteen splits the study lists under its first mechanical check.

Both checks run only when `board.Filing` is false: the gate, `raddle-propose` and `raddle-approve`.
Raddle-File's pre-filing check passes filing as true and files the proposal approval fixed, dropping gone edges as it does today, so an edge that landed after approval does not halt a filing.
The bound on `edges_left_out`: it waives only `depends-missing` for the slugs it lists, each with a stated reason, and the operator reads the reason in the proposal before approval.

`Check` appends `missingEdges`'s findings after `dependencies`'s.

`TestCheck` (tier0) changes and gains rows:
- `DependsOnCheckedEntryGoneFromTheBoardPasses` becomes `DependsOnCheckedEntryGoneFromTheBoard`, wanting `depends-landed`;
  `DependsOnCheckedEntryGoneFromTheBoardPassesWhileFiling` stays as it is and still passes.
- A part depending on `done-task` wants `depends-landed`.
- An open task labelled `mod-z` with `Packages` `internal/a` and no edge wants one `depends-missing`; `part-b` reaches it through `part-a` only once `part-a` names it.
  The same with `part-a` depending on it passes.
  The same with an `edges_left_out` entry with a reason passes, and one with a blank reason wants `depends-missing`.
  The same with `Filing` set passes.
- An `InFlight` run with path `internal/b/x.go` and no edge wants one `depends-missing`.
`TestCheck_DetailNamesTheWayForward` gains a `depends-missing` row wanting the slug, the package, `depends_on` and `edges_left_out` in the detail.
The rows add well under 0.1 seconds to one tier0 run.

The spec's part keys gain `edges_left_out`, optional, a list of `{slug, reason}`.
Its `## Checks` list gains `depends-landed` and `depends-missing` after `depends-unknown`, each saying it runs only outside Raddle-File's filing check.
`raddleparser/doc.go` gains a sentence on the two checks and on `InFlight` and `Packages`.
The stencil's dependency bullet in Step 3 replaces "and tell the operator which and why" with listing the edge in the part's `edges_left_out` with the reason.

**ImpactSummary:** `Check` gains two board-reading refusals that run outside filing; `Part`, `BoardEntry` and `BoardContext` gain fields that existing callers leave empty; one `TestCheck` row now wants `depends-landed`.
