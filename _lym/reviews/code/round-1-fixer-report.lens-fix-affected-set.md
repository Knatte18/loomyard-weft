```yaml
lens: fix-affected-set
outcome: reported
```

**Findings for lens fix-affected-set** (the fix covers the review's own sites; I found one site the review did not name).

Checked: F7 (every `BoardEntry` constructor), F3 (every `readPeerLine` caller), F6 (every doc or code site naming the checks that Raddle-File skips).
Unchecked: F2, F4 and F5, which are not set-premise findings.

1. **MEDIUM**, `internal/loomshed/raddlefile.go:510` (`raddleBoardEntries`), a twin of F7's change that was left as it was.
   - The F7 fix adds `BoardEntry.DependsOn` and fills it in `internal/loomcli/raddlecontext.go:103`, but `raddleBoardEntries` builds `BoardEntry` with no `DependsOn` (and no `Paths`).
   - `reachable` now follows a board entry's `DependsOn` for every caller, not only `missingDependencies`. That includes `sharedPackages` and `criteriaNameDecisions`, which run at Raddle-File too.
   - Two parts with no edge between them that list a common package can be ordered through a board task's own edge, such as part-a depending on `gate-task`, which depends on part-b. That passes at propose and approve, because the context from `raddleBoardContext` carries `DependsOn`.
   - At Raddle-File the check is built from `raddleBoardEntries`, which has no edges. `packages-shared` and `carried-decision-unbuilt` then refuse a proposal that was approved.
   - Neither check is skipped while filing, so this is a new approve-versus-file divergence, the same kind as F6's.
   - I did not read the call site that passes `raddleBoardEntries` into the filing-time `BoardContext`. Its name and the filing context in the review suggest it is the re-check at Raddle-File, but I did not confirm that.
   - Fix to consider: add `DependsOn: task.DependsOn` at line 510, and add a filing-time row to `TestCheck` or `raddlecheck_test.go` for that case.

2. F3: no findings. `readPeerLine` has three non-test callers: `peers.go:306` and `peers.go:346` (its definition), which already surface `Unreadable` in the peers listing, and `raddlecontext.go:114`, which the fix now logs.

3. F6: no findings. The only sites that name the skipped checks are `contracts/specs/raddle-proposal-spec.md:122`, which the fix updated, and the `partSizes` doc comment, which the fix updated. The spec's `cost-line-sum` entry (line 119) states the check without a filing note, which matches the line-122 rule.

Calls made:
- One `Bash` call with three greps, for `BoardEntry{` constructors, `readPeerLine(` callers and the `cost-line-sum` / `depends-missing` doc sites; my context held only the files the fixer read.
- One `Read` of `internal/loomshed/raddlefile.go:490-530`, to see the constructor at line 510, which the fixer's context did not hold.

No throwaway repositories created.
