```yaml
lens: code-correctness
outcome: reported
```

Lens code-correctness: run each changed function, branch and error path of the diff by hand.

Changed code paths and the cases I ran:

- `asksForFarm` (farmroute.go:165), whose body is unchanged. I ran four cases:
  - host "" with placeOn "" returns false. That is correct: the call did not ask for the farm.
  - host "farm" with placeOn "" (a plain worktree, or the farm off) returns true. That matches the new comment's "--host".
  - host "" with placeOn "farm" (the hub's own worktree with the farm on, setting farm) returns true. That matches the new comment's second sentence.
  - host "auto" with placeOn "auto" returns false. Correct.
- The new comment on `asksForFarm`: "The setting counts only on a call with no --host, which reads it only in the hub's own worktree with the farm on". I checked it against run.go:198-199 and `gateHost` (farmroute.go:178-189). `gateHost` returns `request.host` when it is non-empty, so `placeOn` can equal the setting only when host is "". Correct.
- The new comment on the `placeOn` field (run.go:495-497), "empty, read as auto, unless the call runs in the hub's own worktree with the farm on". The guard at run.go:198 is `inHub && plainRoot == "" && cfg.Farm.Enabled && cfg.Farm.Listen != ""`. Outside that guard `placeOn` stays "". `farmBar` bars local only on "local", and `weighMachines` pins only on "farm", so "" behaves as auto. Inside the guard, a failed read of the setting also returns auto (farmroute.go:186). Correct.
- doc.go:520-521, run through `runGreenAware` (run.go:613-616):
  - Hub worktree, --host farm, farm off: `farmBar` returns "gate.farm.enabled is false", `asksForFarm` is true, and one line prints. Correct.
  - Hub worktree, no --host, setting farm, farm on, tier with farm: false. The `NoFarm` case fires because host is not "farm", and one line prints. Correct.
  - Hub worktree, no --host, setting farm, farm off: `placeOn` is "", so `asksForFarm` is false and nothing prints. That matches line 521's "with the farm on". Correct.
  - Plain worktree, --host farm, farm on, no bar: `farmBar` returns "" because no case covers `plainRoot`. `placeTier` then weighs as auto, since `placeOn` is "". The run may be placed locally (`placed.local`, cause "") with no line naming a rule, or it may go to the farm. Line 520 says such a call "prints one line naming the rule that keeps each tier run on this machine", so it claims a line for a local run that no rule kept local. This is a text-over-code mismatch on a path the diff's sentence covers. Not correct; see F1.
- Test rows, run against the code:
  - "a --host farm call with the farm disabled says why": cfg.Enabled is false, so `farmBar` hits case 1 and `asksForFarm` is true through host. The line is "…not the farm: gate.farm.enabled is false". `onFarm` is false, so it runs locally once and `wantLocal` is 1. With `noFarm` true, the farm-side asserts are skipped. Correct. If `asksForFarm` ignored host, `placeOn` "" would print nothing and the row would fail, so it reaches the --host side.
  - "a tier kept off the farm under an auto host stays silent": `farmBar` hits the `NoFarm` case, `asksForFarm` is false, and nothing prints. `onFarm` is false, so `placeTier` is never reached and no fallback cause line prints. `wantLine` is "", and `strings.Contains(s, "")` is always true, so the silence check carries the row. If `asksForFarm` were true, "not the farm" would print and the row would fail. Correct.
  - The `silent` check matches "not the farm", which every cause line also holds (run.go:636). On this row no cause line can arise because `onFarm` is false, so the row has no false failure. Correct.

Findings:

F1
- severity: LOW
- class: design
- location: internal/gatecli/doc.go:520
- summary: The sentence says a call whose `--host` names the farm prints one line naming the rule that keeps each tier run on this machine. In a plain worktree `placeOn` stays "" and `farmBar` names no reason, so a tier run that the machine weighing places locally prints no rule line. It could be worded as one line for each tier run a rule keeps on this machine, naming the rule.
- evidence: run.go:198 (the guard excludes `plainRoot`), farmroute.go:129-159 (no plain-worktree case), run.go:613-627 (`placed.local` with an empty cause prints nothing).

Tool calls: none.
