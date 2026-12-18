```yaml
lens: board-scope
outcome: reported
```

Lens board-scope: checking how the decision record and support log fit the board.

**Goal points of the entry**
- Group a package's tests by the hub they need, so each template is shared: met by D4, which sets a floor of two copies.
- How a template declares pairs and options: met by D1, D2 and D3.
- How a test that changes a pair gets one of its own: met by D5.
- The order of the packages and the steps the work splits into: met by D6.
- A target per package in git calls, processes and sleep seconds, not wall seconds: met by D7.
  It gives figures for `git_calls`, says `processes` falls at least as much, and says `sleep_seconds` does not rise.
- "The same goes for hubs from `NewOneRepoHub` and `CloneSecond`": met by D2 and D3.
  D4 leaves one-off one-repository and second-clone hubs built per test, which the entry's own rule allows ("a template only one test copies saves nothing").
- The copies stay real hubs, with no recording, snapshot or replay: met in Constraints and Scope.

**Entries, peers and parent commits checked**
- `git-lookups-in-process` (T38, running Darn-Write): no conflict. Scope leaves the production git layer to it, and Open risks covers it moving the before figure.
- `loomcli-core-landing-wiring` (T28) and `loomcli-core-records-await` (T48): no conflict. Scope leaves `internal/loomcli` to them, and D2 and D3 only add fields.
- `test-git-call-sources-decisions` (F4 note): no conflict. This task carries its item 1. Items 2 to 4 stay with T38, with a later per-package step, or open on the note.
- `run-machinery-core` peer: it touches `internal/beamcli` test files (including `dobbydeps_integration_test.go`), `internal/boardengine/beammodes_test.go` and `internal/landingshed` files. Those are text-only overlaps, so no finding.
- `beam-to-root-driven` peer: touches `internal/beamcli/rootdrive_integration_test.go` and `internal/boardengine/ownerplan_test.go`. Text-only overlap, no finding.
- `farm-skipped-tests-run-local` peer: touches `docs/research/README.md`. That is a shared bookkeeping index, so no finding.
- `lym loom peers` lists no parent commits.

**Decision notes**
- No `Decision for hubforge-pair-templates:` note is on the board; the writer's grep of `lym board list` found none. There are no `Added after Discussion` entries.

**Findings**
None against the board.

Outside my lens, one sentence: D7's before figure, "the stored baseline at the part's merge base", may not exist as a per-commit value. The baselines file sits in the Bolt gate directory and is rewritten live by every landing, so the existing-paths or bound-breaker lens may want to check it.

**Tool calls**
1. `lym loom peers`: my context had no peer list.
2. `lym loom peers`, filtered with jq to the paths that overlap this task: the first output was cut off before the overlapping paths showed.
