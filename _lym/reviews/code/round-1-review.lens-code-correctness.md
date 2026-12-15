```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran each function and branch the diff adds or changes with one concrete input and checked the result.

**Cases run**

- `farmLackingPath(location)` with the farm's `Lock` path, which `farmlisten.NewPaths` puts in `<hubScratch>/farm/`. It returns `<hubScratch>/farm/lacking.json`. Correct.
- `recordFarmLacking` with `Packages: nil`, the `default` branch where nothing is lacking. It writes `"packages": null`, which reads back as nil, so the warning is cleared. Correct.
- `recordFarmLacking` with the write failing (lock or mkdir error). `pair.go:326-328` logs a Warn and goes on; the previous notice stays. Pair's own output still names the outcome and the notice is a cache, so this matches the stated design. Correct.
- `farmLackingWarning` with no file. `state.ReadJSON` gives `(zero, false, nil)`; `AcquireReadLock` on a missing farm directory gives `ErrNotExist`, which is let through. Nil packages give `""`. Correct.
- `farmLackingWarning` with malformed JSON. It gets `ErrDecode`, logs at Debug and returns `""`. Correct as designed.
- `farmLackingWarning` with two packages. The line joins them with `", "` and names SSH and the setup script. Correct.
- `runFarmPair`, `probeErr == nil` with `tmux` lacking. The notice is written before the start lock, and a later start failure leaves it accurate. Correct.
- `runFarmPair`, probe unreachable or key refused. The notice is not touched. If it already names another farm machine, it goes stale: see F1. Wrong in that case.
- `runFarmPair`, any other `probeErr`. It refuses before writing, so the notice is unchanged. Correct.
- `run.go:224-227` with listen set and host `local`. No warning. Correct.
- `run.go:224-227` with listen set, host `auto`/`farm`, and a notice that names packages. It prints the warning to stderr, then goes on to the listener start. Correct.
- `run.go:224-227` with listen unset (the `MayJoinFarm` branch). No warning on that call; the next call, after the background pair writes the listen address, warns. Correct.
- `originSlug` and `holdsParentLock` moved to `runparentlock.go`. The bodies match the removed lines byte for byte, and the removed imports are the ones only they used. No behaviour change. Correct.

**Findings**

- **F1 — LOW, design.** Location: `internal/gatecli/run.go:225` (the check) and `internal/gatecli/pair.go:323-328` (the write).
  - Summary: the warning never checks that the notice names the hub's current farm machine.
  - Case: the hub is paired with machine A, which lacks `tmux`, so the notice reads `{A, setupA, [tmux]}`. The operator re-pairs with machine B, which does not answer, so `probeErr` is `errFarmUnreachable` and no notice is written.
  - Result: every gate call keeps warning that A lacks `tmux` and says to run A's setup script. That is a machine the hub no longer uses. Following the advice (`lym gate farm pair`) probes B, not A, so the warning stays until B answers.
  - Evidence: `farmlacking.go:43-55` compares nothing against `cfg.Farm.SSH`, and `pair.go:323` writes only when `probeErr == nil`.
  - Fix: in `run.go`, warn only when `notice.SSH == cfg.Farm.SSH`; or have pair clear or rewrite the notice when the destination changes.

**Tool calls**

1. `farmlisten.NewPaths`, the tail of `state.readJSONUnlocked`, and `lock.AcquireReadLock`. My context lacked the farm directory under `Lock`, the decode-error path, and how a read lock behaves when its file is missing.

I created no throwaway repositories.
