```yaml
lens: bound-breaker
outcome: reported
```

Task: bound-breaker lens. I tried to break each claim and bound the record states.

**Claims attacked**

- D2: the farm fallback outcome can become rows of a `tier0` table with no change of behaviour. **Broken.**
- D2/D5: `farmcore`'s peer-choice table holds the stay-here answer, and `gatecli`'s decision over it stays tested. **Broken.**
- D2: `choosePeerFarm` reads the peer record, so it is no `tier0` row's subject. **Broken as a reason**: the decision that loses its test is `peerCause`, which is pure.
- D5 Kept, and the D5 criterion: `TestFarmPair` holds the refusal of any user other than the farm user. **Broken.**
- D7 and its criterion: the before/after `tier1` processes are comparable, and "after not above before" can be met. **Broken** by a parent merge in the middle of the run.
- D7: evidence that the call measured the package, through `measured` falling in the same second as the `tier_runs` `start`. **Held**: `measured` is the record's `Start` (`internal/gatecli/report.go:330-331`).
- D6: neither package holds a `tier2` test. **Held**: the only `tiergate.Require(t, 2)` sits in a fixture string at `internal/gatecli/scope_test.go:26`.
- D6: may a run session execute the redundancy command? **Held**: `gate.yaml` `refuse_raw` lists only `go test`. Most `gatecli` `tier1` files reference `lymbin`, so their tests land in "no coverage", which the record already routes to the hand check.
- D4: a step keeps exactly its `//lym:only` keys, while "the attempt and modules rows" sit inside the finalize-marked live flows. **Broken** under one reading.
- D4: merging the peer-link and own-user flows. **Held**: both are marked `//lym:only finalize` (`farmpeerlink…:61`, `farmlink…:72`).
- D3: cites `scopesHub` as an existing helper. **Broken**: no such symbol; only `detachRig` exists.
- D2 bounds on `gatecore` staying leaf-only and no `lymnet/` file changing. **Held**: nothing in the record moves a farm fact into `gatecore`.
- Constraint that no production file grows. **Held**: an extraction shrinks the source file. `farmroute.go` is at 976 lines and the farm rules go to a new file.

**Findings**

1. MEDIUM · design · `_lym/discussion/decision-record.md` D2, "Farm fallback outcome" bullet, and D4's `TestFallbacksOverAScriptedFarm` line
   - The fallback outcome depends on the order of reads and effects, so no pure fact function computes it unchanged.
   - In `runFarm` (`internal/gatecli/farmroute.go:476-520`), `e.ctx.Err()` is re-read after the attempt (478-481) and after the budget re-run (499, 501).
   - `checkBudget` runs the farm or local re-run itself through `rerunOnFarm` and `rerunOnLocalSlots` (591-655). Its outcome (refused re-run, no local slots, local build failed) comes from those effects, not from facts read beforehand.
   - The lease release order is itself what the scripted rows assert: `release()` at 496 and 508, and the harness checks "the farm lease is still held during the local attempt" plus one held slot (`internal/gatecli/farmroute_integration_linux_test.go`, `runFallbackCase` observe block, about lines 403-408).
   - Cutting that test to "one flow" once its rows move loses those ordering assertions, and a `tier0` row cannot hold them.
   - Fix: limit D2's farm rows to the pure parts (`farmRerunCause`, the bar-to-cause translation, the tool-skip judgment). Keep the scripted rows whose outcome rests on effect order, such as the refused or no-slot re-runs and the lease release before a local attempt, as rows of the kept scripted flow.

2. MEDIUM · design · `_lym/discussion/decision-record.md` D2, "Peer stay-here reasons" bullet, and D5's lower-package bullet
   - Deleting the `stayWithNoFarm` subtests leaves `gatecli`'s own decision over `farmcore`'s answer untested.
   - That decision is `peerCause(choice, cfg)` (`internal/gatecli/farmpeer.go:113-137`). It maps each `PeerChoice` bar to a way-forward with Go-filled key names and peers: "matches %d of the peers", "approves no peer of", `lym peer approve`.
   - The only tests asserting those texts are the subtests themselves (`farmpeerlink_integration_linux_test.go:169,179`), plus one "approves no peer of" check in `pair_integration_linux_test.go:316`. No `tier0` test calls `peerCause`.
   - This contradicts D5's "the `gatecli` decision over that answer stays tested".
   - `peerCause` is pure over plain values, so "no `tier0` row's subject" holds for `choosePeerFarm` only.
   - Fix: D2 moves the subtests' Go-filled values into rows of a `tier0` table over `peerCause`, extending `TestFarmBar` or its farm-helper table, before the subtests go.

3. MEDIUM · consistency · `_lym/discussion/decision-record.md` D5 Kept (`TestFarmPair`) and the `D5:` acceptance criterion
   - `TestFarmPair` asserts only a `root@` destination (`internal/gatecli/pair_integration_linux_test.go:161-169`).
   - The rule is `target.user != lymdirs.FarmUserName` (`internal/gatecli/farmssh.go:147`). A regression to `== "root"` accepts `alice@host` and `TestFarmPair` still passes.
   - So "`TestFarmPair` still fails when an SSH destination of a user other than the farm user is accepted" is false today, and the record calls the test kept as it stands.
   - Fix: D5 adds a non-root, non-farm-user destination as an assertion of `TestFarmPair`, or narrows the kept claim and the criterion to root.

4. MEDIUM · design · `_lym/discussion/decision-record.md` D7 and the `Review: D7` criterion
   - "Processes after not above before" breaks once the run merges its parent mid-run.
   - `farm-keep-runs-on-septim`'s done-when adds a `tier1` test through the farm kit to `internal/gatecli` (board entry T4). Any parent landing that adds `gatecli` tests does the same.
   - After such a merge, the after-call measures a tree with tests the before-call never ran, so the after figure can exceed the before figure with the cut done right.
   - The merge base also moves, so "before figures are the merge base's lines and counts" no longer matches the tree the before-costs were read on.
   - Fix: D7 re-reads the before figures after each parent merge that touches either package, or states the figures against the same parent commit and names the rise a merge brings in.

5. LOW · consistency · `_lym/discussion/decision-record.md` D4, farm bullet ("with the attempt and modules rows inside them")
   - `TestRunFarmAttemptSendsTheDependencyStreamsAheadOfTheTree` carries no `//lym:only` marker (`internal/gatecli/farmattempt_integration_linux_test.go:68`), and the live flows it would join are marked `finalize` (`farmrun_integration_linux_test.go:554,793,837`).
   - Read as "the attempt rows move into those flows", it breaks D4's own marker rule and takes a light check out of the task gates.
   - Fix: say the attempt test stays its own unmarked test or joins an unmarked flow, or name which existing rows the phrase means.

6. LOW · consistency · `_lym/discussion/decision-record.md` D3, `scopesHub` example
   - No `scopesHub` symbol exists in `internal/gatecli`'s test files. A grep found only `detachRig` (`detachfront_integration_test.go:297`).
   - Fix: name an existing helper.

**Tool calls**

1. `report.go` `measured` lines: to learn what `latest.measured` holds for D7's same-second check; the context had only the output shape.
2. SSH-user refusal texts, peer-cause files, the `scopesHub` and `detachRig` names, and the farm attempt test's imports: to attack D5's `TestFarmPair` claim, D2's peer deletion, D3's example and D4's marker rule.
3. `farmssh.go` `resolveSSHTarget`, test matches for `sshTarget` and the peer texts, and the `farmpeer.go` function list: to confirm the refusal rule and that `peerCause` has no `tier0` test.

No throwaway repository was created.
