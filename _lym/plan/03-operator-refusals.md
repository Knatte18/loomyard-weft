# Card 3 — operator-refusals

**Create:**
- `plan:internal/tenting#RequiredLayerMissing` -> `func RequiredLayerMissing(output string) string`
- `plan:internal/tenting#requiredLayerLine` -> `var requiredLayerLine = regexp.MustCompile("tenter: the grants file sets required: true, and a layer is missing: ([^;]*)")`
- `plan:internal/shuttleengine#markOperatorStep` -> `func markOperatorStep(err error) error`

**Edit:**
- `internal/shuttleengine#refusedStart`
- `internal/shuttleengine#codeRunConfinement`
- `internal/shuttleengine#reviveLine`
- `internal/shuttleengine#Runner.checkTenterStart`
- `internal/shuttleengine#TestRunner_StartsSessionsInTenter`
- `docs/overview.md`

**Uses:**
- `internal/tenting#MissingLayer`
- `internal/tenting#LayerNames`
- `internal/tenting#ErrNeedsOperator`
- `internal/shuttleengine#boltWithPolicy`
- `internal/shuttleengine/doc.go`

**After:**
- `2-agent-cache-policy`

**Intent:**
Halt the run for the operator on the start resolution's operator refusals (D13), and word the refusal of a start that lacks a layer (D10).

- `markOperatorStep(err)` returns `shedengine.MarkRefusal(shedengine.RefusalOperatorApproval, err)` when `err` matches `tenting.ErrNeedsOperator`, and `err` unchanged otherwise.
  `codeRunConfinement`, `reviveLine` and `Runner.checkTenterStart` wrap the error of their `tentConfinement` call through it, after the `shuttle: resolve the tenter ...` wrap they add today.
  That error is the agent-cache refusal or the policy refusal card 2 added.
  Its input is a hub whose approved copy declares no `agent_cache`, or whose per-hub cache or a tent setting's directory beneath it is a link, as `forAgent` refuses it.
  No other resolution error gains the mark, so a policy that fails to parse still halts no run.
- `tenting.RequiredLayerMissing(output)` answers the layer list of tenter's v0.16.0 refusal line.
  That line opens `tenter: the grants file sets required: true, and a layer is missing:` (tenter `cli/command.go`).
  The answer is the list up to the `;` that opens tenter's own way forward, or "" for any other output.
  Its doc names the line and the release.
- `refusedStart` keeps the `RefusalOperatorApproval` mark on every tenter refusal and picks the way forward by the refusal's text:
  - A required-layer line: the way forward names the missing layers, by `tenting.LayerNames` of `RequiredLayerMissing`'s answer.
    It says to restore them on this machine, or to turn `shuttle.tenting` off for the hub, by `keyName(TentingKey)`, from a host shell.
    It drops the approval way forward, since a re-approval of a copy that sets `required: true` does not clear it.
  - A layer enforced at the approval and missing now, as `tenting.MissingLayer` reads tenter's `approval.Check` line: the way forward names that layer and `shuttle.tenting` in the same way.
    It keeps the approval line beside them, worded as the step for a copy that does not set `required: true`, which starts once it is approved again.
    It says a copy that sets `required: true`, the shipped one included, does not start on a re-approval while the layer is missing.
  - Any other refusal keeps today's way forward.
  The input of the first two is a check start on a machine without a layer, such as `namespaces` under a restricted user namespace.
  Its doc says what each branch names.
- `docs/overview.md`'s sentence on an approved policy whose approval had a layer the machine lacks now gains the `required: true` refusal.
  The sentence names the layer and `shuttle.tenting` as the way forward, and says that both halt the run for the operator.

Tests, in `TestRunner_StartsSessionsInTenter` (tier0), beside `ARefusedStartStartsNoSession`:
- `ARequiredLayerMissingStartsNoSession` takes the check error
  `errors.Join(tenting.ErrRefused, errors.New("tenter: the grants file sets required: true, and a layer is missing: namespaces (user namespaces are restricted); way forward: restore the layer, or drop required: true and approve again"))`.
  It wants `wantErrText` `namespaces` and `shuttle.tenting`, `wantRefusal` `shedengine.RefusalOperatorApproval`, and `wantErr` `tenting.ErrRefused`.
- `ALayerMissingSinceTheApprovalStartsNoSession` takes the check error
  `errors.Join(tenting.ErrRefused, errors.New("tenter: namespaces was enforced when config /h/_bolt/_tenter was approved and is missing now; run tenter approve"))`.
  It wants `wantErrText` `namespaces`, `shuttle.tenting` and `tenter approve`, `wantErr` `tenting.ErrRefused` and the same refusal mark.
- `AnOldPolicyCopyStartsNoSession` runs in a hub whose Bolt checkout is one of its own, staged through `boltWithPolicy` as `inGitCheckHub` is.
  Its policy is `placeholders:\n  worktree: {kind: dir}\ngrants: {}\n`, which declares no `agent_cache`.
  It wants `wantErr` `tenting.ErrNeedsOperator`, `wantErrText` holding that policy's grants file and `lym tenter approve`,
  and `wantRefusal` `shedengine.RefusalOperatorApproval`.
These rows add about 0.1 seconds to one `tier0` run.

**ImpactSummary:** `refusedStart` changes only the way forward of two refusal lines and keeps its mark; three resolution sites gain the operator mark on one sentinel; `shuttleengine`'s other errors are untouched.
