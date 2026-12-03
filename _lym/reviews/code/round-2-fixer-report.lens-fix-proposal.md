```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the F1 proposal the fixer carried out (a pass posts the detach notice, deduplicated by a marker).

1. **BLOCKING**: `internal/battencli/catchup.go#catchUpRun` / `noticeDetached`. The proposal does not reach a run detached mid-run while the dobby drives it, which is F1's own premise and the incident's shape.
   - `battenPreRun` runs `catchUpRun` only when `!c.continuePass` (`arm.go:798-814`).
   - `planPass` (`internal/dobbyengine/passes.go:179-200`) gives `passContinue` to a Run-Shed run with no full pass owed and no lift, probe ticks included.
   - A detach made while such a run is driven, with no catch-up owed, therefore meets neither the pass's catch-up nor `reportDetached`. No notice goes out until something else forces a full pass, a hand `lym batten run` or an owed catch-up.
   - The review's claim that the run "is met only by its own pass's scoped catch-up" is false for continue passes. The new `doc.go` bullet is worded narrowly enough to stay true, but F1's "reported once" is still unmet on this path.

2. **MEDIUM**: `catchup.go#noticeDetached`, marker removal and its comment ("once per detach", "so a later detach is told again"). The marker is removed only by a non-continue pass's successful catch-up.
   - Case: detach; a full or hand pass posts and writes `catch-up-detached-posted`; the branch is checked out again; the run goes on through continue passes only (or the dobby's own catch-up, which never touches the marker); the run is detached again; the next full or hand pass finds the marker and posts nothing.
   - The later detach is silent at this notice. The `doc.go` bullet ("only after such a pass's catch-up has stopped listing the run") describes this, while the code comment promises once per detach.
   - `TestCatchUpRun_DetachedRunIsToldOncePerDetach` passes because its step "a run no longer detached" supplies exactly the intervening catch-up that this case lacks.

3. **LOW**: the pass's marker and the dobby's `catchUpDetached` memory are independent, so one detach can be told twice.
   - Case: the dobby's owed catch-up posts through `reportDetached`, then a hand `lym batten run` or a full pass runs `catchUpRun`, finds no marker and posts again.
   - The reverse order happens when a dobby-spawned full pass on a run just taken by another machine posts, exits `PassExitOwnedElsewhere`, and the owed catch-up (`passes.go:589`, `:621`) posts the dobby's notice.
   - The board entry asks for one report.

I checked the marker against run cleanup: `emptyScratch` removes every non-lock file, so I found no problem there.

I created no throwaway repositories.

Tool calls:
- Grep of `passes.go` for continue/full pass sites and of `cleanup.go#emptyScratch`: my context had neither.
- Read of `passes.go` `planPass` and `passExited`: my context had neither body.
