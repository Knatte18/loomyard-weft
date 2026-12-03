```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the decision that asks for it (code-scope lens).

**Decisions**
- **G1** (Goal, `gate-host-farm-claim-wider-than-code`): make the text on `--host farm` claim no more than the code does.
  Built by C1, C2 and C3.
- **G2** (Goal, `stays-local-line-untested`): add a test for the stays-local line.
  Built by C4.
- **G3** (Goal, landing ask): check the `doc.go` sentence on `beam.gate_host` against `asksForFarm` and `runGreenAware`, and bring it in line.
  Built by C1.
- **A1** (Added after Discussion, parent, "No bug fixed: comments and test rows only"): correct the doc.go:520 and `placeOn` comments.
  Also add rows to `TestRunFarmFallsBackAndRerunsLocally`: a `--host farm` call prints the line, and a call that did not ask for the farm stays silent.
  Make no production behaviour change.
  Built by C1, C3 and C4.
  No production code changes; the record says red-first does not apply.

**Changes**
- **C1**: `internal/gatecli/doc.go:520-521`, the sentence on when the stays-local line prints.
  Traces to G1, G3 and A1.
- **C2**: `internal/gatecli/farmroute.go:162-164`, the `asksForFarm` doc comment.
  Traces to G1.
  A1 does not list it, but C1 forces it: it states the same condition, and C1's correction would leave it claiming the wider condition.
- **C3**: `internal/gatecli/run.go:495-496`, the `placeOn` field comment.
  Traces to A1, which names the `placeOn` comment, and to G1.
- **C4**: `internal/gatecli/farmroute_integration_linux_test.go`, which adds the `hostFlag`, `farmDisabled` and `silent` fields, two rows, the `host: tt.hostFlag` wiring, `Enabled: !tt.farmDisabled` and the silent assertion.
  Traces to G2 and A1.
  The `--host farm` row is A1's "a --host farm call prints the stays-local line".
  The auto-host row is A1's "a call that did not ask for the farm stays silent".
  The field and rig wiring are forced by those rows.

**Findings:** none.
Every change traces to a decision or is forced by a traced change, and every decision is built by at least one change.
No commit carries a `Pattern-Departure:` trailer, and none is needed.

Outside this lens: whether C1's "each tier run" holds for a `--host farm` call in a plain worktree is a correctness question for the handler or code-correctness. So is the unchanged `cli.go:224` comment "empty reads beam.gate_host", which belongs to code-affected-set.

Tool calls: none. I created no throwaway repository.
