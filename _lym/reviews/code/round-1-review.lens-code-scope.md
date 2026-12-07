```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the board entry, and each goal point to the changes that build it.

**Decisions.** The answer key is the decision record alone. Its `## Goal` holds the board entry, and it has no `Added after Discussion` entries.
- **G1:** state in the `done: false` answer and in the help that a tree change makes the next call a new run.
- **G2:** "Better": a poll after a tree change reports or joins the running call, and abandons it only on an explicit request.

G1 and G2 are offered as alternatives, so G2 replaces G1's literal wording. G1's underlying ask still holds: the answer and the help must tell the caller what a tree change does.

**Per change:**
- **C1 – join over a changed tree.** `gatecore.RunFacts` / `ChooseRun` / `RunJoinChangedTree` (`internal/gatecore/detach.go:158-203`). `joinable` drops the tree comparison and `joinState.treeChanged` is split out (`internal/gatecli/detachfront.go:424-441`). `startOrJoin` uses the facts (`detachfront.go:610-643`).
  - Traces to G2 ("join the running call").
- **C2 – report the change.** `GoingFacts` / `Going.TreeChanged` and the message suffix (`detach.go:363-440`). `tree_changed` in `answerRunGoing` (`detachfront.go:933+`). `ReplayFacts` / `ReplayVerdict.TreeChangedLine` and `replayedTreeChangedLine` (`detachfront.go:539-558`).
  - Traces to G2 ("report"), and carries G1's ask that the answer tell the caller.
- **C3 – explicit abandon.** `RestartFlag` (`detach.go:27-29`), the `--restart` flag on `gate test` (`cli.go`) and `gate card-verify` (`cardverify.go`), `testRequest.restart`, `frontCall.restart`, and wiring through `cappedCall` / `runCardVerify`.
  - Traces to G2 ("abandon it only on an explicit request").
  - `card-verify` goes through the same front and had the same defect, so giving it the flag is forced by C1.
- **C4 – `--restart` joins a run over the current tree** (commit `738ccf0`, `ChooseRun`'s `TreeChanged &amp;&amp; Restart` case).
  - Traces to G2: an explicit request must not abandon the run the caller's own first call started when it polls again.
- **C5 – an ended, undelivered run (a `fixing` one included) over a changed tree is replayed with the tree line instead of being superseded** (`joinable`'s dropped comparison for `hasExit` runs; `treeChanged` reports change for an ended `fixing` run).
  - Traces to G2: this is still the poll after a tree change of a call that was running at its last `done: false`.
  - Whether replaying it is correct is the correctness lens's to judge. On scope it is no new request.
- **C6 – help of both verbs, `internal/gatecli/doc.go`, `docs/overview.md`.**
  - Forced by C1–C3, which made the old text stale. Also carries G1's "in the help".
- **C7 – tests** (`detach_test.go`, `detachfront_test.go`, `detachfront_integration_test.go`).
  - Forced by C1–C4.

**Per decision:**
- **G1:** C2 and C6, in the form G2's behaviour gives it.
- **G2:** C1, C2, C3, C4 and C5.

**Findings:** none. Every change traces to G2 or is an edit a traced change forces, and no goal point lacks a change. No commit in the range carries a `Pattern-Departure:` trailer, and nothing needs one.

Throwaway repositories created: none.

Tool calls: none; every file this lens needed was already in my context.
