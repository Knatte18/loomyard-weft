```yaml
lens: code-affected-set
outcome: reported
```

**Per change, the affected set and whether the diff covers it**

1. **Circling verbs admit one settler per stop** (`circling.go` `settlerRefusal`, the verb's help text, and the `doc.go` paragraphs). What I checked against it:
   - **Help text and package doc:** updated in the diff. No other "check no caller identity" claim is left anywhere in `internal`, `contracts`, `cmd`, `plugins` or `pattern`. Covered.
   - **Arbiter stencil** (`contracts/stencils/loom/loom-template-arbiter.md:76,134` and "A refusal from any repair verb makes you hand on, quoting the refusal"): this matches `circlingWayArbiterDone`. Covered.
   - **Bouncer decide fragments** (`bouncer-fragment-decide-open/capped/operator.md`) and `parent-directive-parent.md:37`: these name the verbs only, and the refusal carries its own way forward. Covered.
   - **`orch-role.md`** escalation paragraph: updated, but see F1.
   - **`contracts/orchrole/role-autonomy.md:71-77`** (the dobby chase of an arbiter attempt left with no driver and no live arbiter, told to settle with a circling verb): **not covered** (F1).
   - **`docs/overview.md:1139,1313`:** lists the verbs and makes no identity claim. Covered.
   - **`runArbiterStrand` extraction:** its callers are `newDecisionDeps` and circling `preRun`, and behaviour is unchanged. Covered.
   - **Marker readers** (`battencli/wire.go:1458`, `shedarbiter/call.go`): both read the same `shedrun.ArbiterMarker(..., SelfRunID)` path. Covered.
2. **Gate hold** (`gatehold.go`, `Runner.Send`, `Runner.SessionIdle`, `Wait`, `evaluateGate`). What I checked against it:
   - **`SessionIdle` callers:** creel `hubDelivery.Idle` holds as intended. `orchcli`/`orchengine/pause.go:200` probe the orch strand, which is not a gated run, so they are unaffected.
   - **`Send` callers:** creel `hubDelivery.Send` maps the error to `ErrBusy` and requeues. `tenderengine/resume.go` and `seatengine/notice.go` already treat `SessionBusyError` as a retry. `loomcli/resume.go:189` sends to the driver strand, which is not a gated writer run. Covered.
   - **The run's own re-prompt and pending send:** these go through `sendThroughPause`, not `Runner.Send`, and run after `endGateHold`. Covered.
   - **`waitmark.go` package doc** ("no shuttle decision reads them"): the hold is a separate file, so that doc still holds. Covered.
   - **`PATTERN-lym-files`:** the file sits in the shuttle run directory under `.lym`, a cache. Covered.
   - **`shuttleengine/doc.go`:** updated. Covered.
3. **Orch-role wording** (record before reply, no promise-only reply): the parent stencils it affects were checked as above, and nothing contradicts it. Covered.
4. **Commit messages and departures:** the range has no `Pattern-Departure:` trailer, and no PATTERN changes were declared. The `Root-Cause:` trailers on 151c72702 and acc62dc6a name defects the diff removes. Covered.

**Findings**

- **F1.** MEDIUM, class `consistency`.
  - **Location:** `contracts/orchrole/role-autonomy.md:73-75`, together with `internal/loomcli/circling.go` `circlingWayArbiterHolds` and `contracts/orchrole/orch-role.md:185-186`.
  - **Summary:** the role tells the orch to settle with a circling verb as soon as "an arbiter attempt at a halted stop left with no driver and no live arbiter" is chased, once the driver start grace has passed. The arbiter's in-flight marker is still there in that case, because `shedarbiter/call.go:518` `finish` never ran. So the new `settlerRefusal` refuses the orch until the marker's deadline passes. The refusal's way forward ("the run's driver hands the stop back when the arbiter hands it on or its deadline passes") and orch-role's added line ("settle the stop once its hand-on reaches you") both assume a living driver that will hand the stop on, and here none exists. The diff changed what a circling verb does in this case and left `role-autonomy.md` unchanged.
  - **Fix:** make the refusal and both role texts say that the verbs admit the orch once the named deadline has passed, with or without a hand-on.
  - **Evidence:** `contracts/orchrole/role-autonomy.md:71-77`, `internal/loomcli/circling.go` `settlerRefusal` with `arbiterHold` (`time.Now().Before(marker.Deadline)`), `internal/shedarbiter/call.go:516-520`.

Tool calls:
1. grep for leftover caller-identity claims and for stencils naming the circling verbs: the context lacked the stale-claim set.
2. grep the bouncer and parent stencils, the specs, and `orchengine/pause.go`: the context lacked these readers of the changed behaviour.
3. grep the specs and docs for circling and the marker, plus `loomcli/resume.go`'s busy path: needed to check the `ErrSessionBusy` callers and the doc set.
4. grep `docs/overview.md` and `role-autonomy.md` for circling: the context lacked the role docs that tell the orch when to settle.
5. sed `role-autonomy.md:66-80` and `overview.md:1310-1318`: needed the exact wording of the dead-driver settle case.

I created no throwaway repositories.
