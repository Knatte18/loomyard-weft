```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. For each function and branch the diff adds or changes, I ran one concrete input through the code.

**Cases run**
- `withTimeoutMin`, first reading. With last=wait=0, a first reading of d ≤ 10s counts d. A first reading of d &gt; 10s (a late goroutine start) counts 0, so at most one poll of awake time is lost. Correct within one poll.
- `withTimeoutMin`, rows `ASuspendBetweenTwoPolls` (0 then 21h, timeout 25s → step 21h capped to 10s, polls [10s,10s]), `APollLateByLessThanAPoll` (0 then 19s → 19s counted, left 6s, polls [10s,6s]) and `TheLastPollWaitsOnlyWhatIsLeft` (1s then 3s → cancel). All correct.
- `withTimeoutMin` with timeout 0: left ≤ 0 on the first reading, so it cancels at once, as at the base. Correct.
- `withTimeoutMin` on Linux and macOS: Go's monotonic `nanotime` and timers stand still through a suspend, so no suspended time is charged and `after` does not fire during one. Correct.
- `withTimeoutMin`, a poll late by more than 10s on a starved but awake host: counts only its wait. Every such poll undercounts, so a hung tier on such a host can outlive its bound. See finding 3.
- `elapsedSinceNow`: returns `time.Since(start)`, the monotonic reading. Correct.
- `markedScope` with targets `./lib` and no marked test in lib: the narrowed set is empty and the call is refused with the way forward. Correct.
- `markedScope` with targets `./heldpkg ./lib`, where only heldpkg holds a marked test: heldpkg is kept and lib is dropped with no notice. See finding 1.
- `markedScope`, manual-tier check after narrowing: a manual-tier marked test outside the targets no longer refuses the call. Correct.
- `markedScope` with `-C nested` and `.`: `guardScanDir` returns `request.dir` for both the scan in `withOnlyTests` and the narrowing, so the keys agree. Correct.
- `markedScope` under a scoper other than go, with targets: now refused with the config refusal, where before the targets ran. This is consistent with the documented rule that scope marked needs the go scoper. Not a defect.
- `targetNamesDir`, targets that match: `.` → ".", `./...` → every dir, `./x/...` → "x" and "x/y" but not "xy", `./x/` → "x". Correct.
- `targetNamesDir`, targets that never match:
  - `../x` and an absolute path, which go test accepts;
  - an import path;
  - a mid-pattern wildcard such as `./internal/gate...`, which go test accepts.

  All are refused loudly; see finding 2 for the wording.
- `markedInTargets`, an empty `kept` tier: never created, since tiers are added only on a match. Correct.
- The marked tests are narrowed on a by-value copy of the request, and the only later reader is `sc.guards`. Correct.
- Caller's `-run X` beside a narrowed marked call: `guardStepRun` puts the caller's args first, then `-run ^(&lt;marked&gt;)$`, and go test keeps the last `-run`. The caller's filter is ignored. See finding 1.
- `withOnlyTests`, listing failure on a marked call with targets: now refused rather than warned, since the call would run nothing. Correct.
- `isMarkedCall` now true with targets, so `computeScope` takes `markedScope` before the targets case. Correct.
- `withGateScope` with targets: returns early with cards kept, but cards beside targets is refused by `flagShapeRefusal`. Correct.
- `gateKeyRefusal`, `--copies 2` beside a marked key with targets: refused with the new text, checked before the tier-count check. Correct.

**Findings**

1. **MEDIUM** · design · `internal/gatecli/only.go:108`
   On a narrowed marked call, a caller's `-run` for a test the key does not mark runs only the key's marked tests and exits 0, and stderr says nothing. A target package with no marked test is also dropped silently when another target matches. This is the "selected test never ran, exit 0" failure of #298, and the board entry's fallback, a line on stderr, is not emitted.
   Evidence: `internal/gatecli/tierrun.go:900` puts the caller's args before the guard's `-run`, and `internal/gatecli/only.go:73-76` clears only `held`, not `marked`, when a filter flag is present.

2. **LOW** · design · `internal/gatecli/only.go:116`
   For a target spelled as an absolute path, an import path, a parent-relative path or a mid-pattern wildcard, the refusal says "no package that X names ... holds a test marked", even when that package does hold one. The text misstates why the call was refused, which is that the spelling is not one `targetNamesDir` accepts.
   Evidence: `internal/gatecli/only.go:152-163`.

3. **LOW** · design · `internal/gatecli/tierrun.go:262`
   On a platform whose monotonic clock stands still in a suspend (Linux, which the summary names), a poll more than one poll late can only be awake time, such as CPU starvation. Capping it to the wait undercounts the bound, so a hung tier on a starved host can run far past `timeout_min`.
   Evidence: `internal/gatecli/tierrun.go:286-294`.

No tool calls made.
