```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, I traced what else it affects (callers, tests, docs, rule files, commit message) and checked whether the diff left any of it wrong.

**Affected set per change**
- **`shuttleengines.InProcessReed` (new) and package doc.** The PATTERN background, `docs/overview.md` and the remaining `reedengine.New` callers describe it. The PATTERN rule is wrong (finding 1) and the overview is stale (finding 4).
- **The `InProcessReed` switch in areacli, adoptcli `primeReed`, hubgeom `reviveWorktree`, pairteardown `reedEngine` and tendercli `newShuttlePair`.** Each package doc was updated.
  - The tendercli doc does not match the `HubDeps` behaviour (finding 2).
  - Area boot-session is started by the supervisor's launcher, which does not set `LYM_TENTED`, so it is not over-refused. Covered.
- **reedcli `wireLocation`.**
  - Its callers are the pre-run (host only), `detach` (the pre-run refuses it inside a tent first), `DownWorktree`, beamcli `hubstop` and dobby's `CloseParked`.
  - The reedcli doc line was added and is correct.
  - The change description says `lym beam stop --all` now refuses; it does not (finding 3).
  - The beamcli doc is not updated (finding 5).
- **orchcli `wireHostCLI`, `BeamUp` and `BeamDown`.**
  - Their callers are beamcli start/stop, battencli cancel `StopBeam`, loomcli pawl, adoptcli deps/holdcheck and `BeamUpWorktree`.
  - The orchcli doc is updated. The beamcli doc for `start`/`stop` is not (finding 5).
  - Existing tests in `orchcli/beamdown_test.go` and `start_test.go` set no tent mark, so they are unaffected.
- **creelcli `HubStrands` tent check.**
  - Its callers are `slackcli/wiring.go:202` (the error passes into the pane check's `StrandsErr`) and `orchcli/remotecontrol.go:355,360` (rc-on is refused before it is reached inside a tent).
  - The creelcli doc is updated.
  - No test calls `HubStrands` while tented: `creelcli/cli_test.go:882` sets the mark only for a post. Covered.
- **loomcli `loomPreRun` tent check.** The loomcli doc is updated. Loom's `wire` keeps calling `reedengine.New` directly, which contradicts the PATTERN wording (finding 1).
- **battencli `taskReed` refactor and the ratchet entry.** `wire.go` has 1772 lines, matching the new ratchet value. Its callers are `childDriverAlive` (`wire.go:1306`, `dobbynotice.go:359`). The battencli doc is updated. Covered.
- **PATTERN-strand-broker background.** No changes are declared in the directive, so there is nothing to check for landing. The rule text is wrong (finding 1).
- **Commit message.** There is no `Pattern-Departure:` or `Loosened-Check:` trailer and none is needed. The `Root-Cause:` trailer is missing (finding 6).

**Findings**

1. **MEDIUM, consistency.** `pattern/PATTERN-strand-broker.md:53-58`.
   - The new rule says a caller that builds the in-process reed engine outside the seam builds it through `shuttleengines.InProcessReed`. Many callers still call `reedengine.New` outside the seam: `internal/loomcli/wiring.go:707`, `internal/orchcli/cli.go:292`, `internal/burlercli/wiring.go:209`, `internal/webstercli/wiring.go:342`, `internal/orchroute/live.go:61`, `internal/reedcli/list.go:104`, `placewindowchild.go:207` and `watchdog.go:370`.
   - The text says `TestInProcessReed` holds the rule, but that test (`internal/shuttleengines/access_test.go:21-64`) checks only the builder's own refusal, not which builder callers use.
   - Evidence: the grep output for `reedengine.New(` in my context.

2. **MEDIUM, consistency.** `internal/tendercli/doc.go:82-83`.
   - The doc says a verb that reaches the pair's strands builds the in-process engine and refuses inside a tent.
   - In fact `HubDeps` builds a pair for every task pair at wiring time (`deps.go:75-77`). So every `HubDeps` verb, including `tender status`, which writes nothing, refuses inside a tent once any task pair exists.
   - With no task pairs, the prime's refusal is turned into a Warn (`deps.go:87-89`) and `Deps.Prime` is left nil. `tenderengine/resume.go:730` then simply skips the prime instead of refusing.

3. **MEDIUM, consistency.** `_lym/landing/summary.md`, the "One builder" bullet.
   - It claims `lym beam stop --all` refuses. In fact `stopAll` (`internal/beamcli/hubstop.go:89-95`) spawns a detached process and returns its pid as success.
   - Only the detached child meets the refusals, and `runHubStop` records them as failures that go to lym's log (`hubstop.go:229-232`; `internal/beamcli/doc.go:244`).

4. **LOW, consistency.** `docs/overview.md:764`.
   - It still says every verb that reaches reed takes its access through the `shuttleengines` seam.
   - The diff adds a second, documented route outside the seam (`InProcessReed`, plus direct tent checks), and the overview is not updated.

5. **LOW, consistency.** `internal/beamcli/doc.go:218-245`.
   - The `start` and `stop` sections describe `orchcli.BeamUp`/`BeamDown` and `stop --all` but say nothing of the new refusal inside a tent.
   - Inside a tent, `stop --all`'s refusals reach only the detached process's log.

6. **LOW, consistency.** Commit `d5d5c0305cb9`.
   - The goal is a bug fix: a tented verb fails late on the socket grant instead of refusing with the host-shell way forward. The rubric requires a `Root-Cause:` trailer for a bug fix when the answer key is a decision record alone, and the range's only commit has none.
   - Evidence: the `git log` output in my context.

Tool calls:
1. Grepped the tent wording in the beamcli, slackcli and tendercli docs, the tests that call the changed functions, and "in-process reed" mentions across docs and code: the manifest held none of these.
2. Read the beamcli doc's start/stop section, `docs/overview.md:755-772`, and listed which tests set the tent mark: needed for the doc and test affected sets.
3. Grepped the creelcli tests for `HubStrands` use while tented: needed to check whether any existing test is broken by the new refusal.
4. Grepped the slackcli doc and `StrandsErr` handling: needed for the affected set of `HubStrands`'s Slack caller.

I created no throwaway repositories.
