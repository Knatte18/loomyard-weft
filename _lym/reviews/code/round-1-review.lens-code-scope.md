```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each hunk of the diff to the Goal's three Idea points.

**Decisions.** The record has no `Added after Discussion` entries.
- **G1:** set `Delegate=yes` on `lym-pane-*.scope` and `lym-area-*-pane-*.scope`.
- **G2:** refuse to tent a start that carries `git_check` when its scope start fails, instead of launching it uncapped.
- **G3:** nested tenter starts, which carry no `git_check`, stay as they are.

**Changes, each mapped to a decision**
1. **proc delegation (G1).** `startScopeArgs`, `startScopeOverBus`, `capScopePlatform` and `CapScope` gain `delegate`. `capProcessMemoryPlatform` passes `true` and `startScopePlatform` passes `false`. The Windows signature and the `proc` docs follow. The test asserts `Delegate` is `b true`.
2. **areaengine (G1).** `capMemory` passes `req.Kind == KindPane` to `CapScope`, and `doc.go` follows. This is the area pane scope the Goal names. Run scopes stay undelegated, which matches the Goal's pane-only wording.
3. **tenting `git_check` detection (G2).** `readGrantsSections` and `Confinement.GitCheck` are set in `forAgent`, with two `TestForAgent` rows. G2 needs the launch to know about `git_check`, so this change follows from it.
4. **`PATTERN-sole-parsers` background edit (forced by change 3).** The grants file's sole-parser entry must name the new section it reads.
5. **shuttle marking (G2).** `Launch.ScopeRequired` is set in `launchWithTenter`. It reaches reed through `strandAddSpec` (start and resume relaunch), `Open`'s `AddSpec` and the account relaunch's `RelaunchSpec`. `doc.go` and the `tenter_test` row follow. The `hubBolt` fixture tweak in `tenter_test.go:670` is forced by that new row.
6. **reed refusal (G2).** `Strand.ScopeRequired`, `AddSpec.ScopeRequired`, `RelaunchSpec.ScopeRequired`, the new `settleUncappedPaneLocked` and the `launchStrandLocked` wiring. `doc.go` and the new refusal test follow.
7. **`capPaneMemoryLocked` returns its cause instead of logging it (forced by change 6).** The refusal needs the cause. As a side effect, the no-cap log line now carries the pid-read failures in `cause`, which `summary.md` declares.
8. **Commit `5d782c6` formatting (forced by changes 5 and 6).** It only realigns struct literals.

**Decisions, each mapped to its changes**
- **G1:** changes 1 and 2. Fully built.
- **G2:** changes 3 through 7. It is built on add, open, account relaunch, resume relaunch, surfacing a hidden strand, and every launch that reads the stored mark. It is only partly built on the revival path (finding 1).
- **G3:** no change, and none is needed. The diff adds no code that tents a nested start, and nothing marks a launch except `launchWithTenter` from the policy. No finding.

**Unrequested scope:** none. Every hunk traces to G1 or G2 or is forced by a traced change. There are no `Pattern-Departure:` trailers.

**Findings**

1. **MEDIUM, scope.** `internal/shuttleengine/tenter.go:382-414` (`reviveLine`), with `internal/reedengine/lock.go:95-118` (`revivalCmd` / `launchRevivedLocked`).
   - **Summary:** G2 is not built on the revival path. A revived start is tented again from the current policy, and the `Confinement` that `tentConfinement` resolves holds `GitCheck`. But `reviveLine` returns only the line, and reed keeps the `ScopeRequired` mark from the strand's last launch. Take a strand first launched before the hub's policy gained `git_check`: after a resume or an if-absent reopen it is tented under `git_check`, and when its scope start fails it still launches uncapped. That is exactly the start G2 says to refuse. The reverse case also happens: a strand whose policy has since dropped `git_check` is still refused.
   - **Evidence:** `tenter.go:400` resolves `confinement`, and `tenter.go:414` returns `lineInTenter(...)` and drops `confinement.GitCheck`. `lock.go:103` rewrites only the line. `lifecycle.go:845` and `strand.go:646` launch with the stored `Strand.ScopeRequired`. `summary.md` (Design decisions) admits the gap as the writer's own choice, and no ruling backs it.
   - **Fix:** have the revival rewrite return the start's `git_check` mark with the line, and set `strand.ScopeRequired` from it before `launchStrandLocked` runs.

**Tool calls**
1. One grep and sed over `internal/shuttleengine/tenter.go` and `internal/tenting/tenting.go` for nested and inside-tent handling, and `forAgent`'s opening. I needed it to judge whether any code path marks or exempts nested starts (G3); my context held only `reviveLine` and `launchWithTenter`.

I created no throwaway repository.
