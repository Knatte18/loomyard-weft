```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens. I reran each finding's set search, and four fix sites cover less than the full set.

**1. MEDIUM — F1 covers one of two `keepOutOfBatches` call sites.**
- The changed text is `landedWhilePreVerifying`, called only at the top of `runFixer` (`finalize.go` ~1420).
- `judgeFixerChange` (`finalize.go` ~1502) also calls `keepOutOfBatches`, then `freeLock`, then `runFixReview`, and it has no landed check.
- `preVerify` reaches it through `gateAndFix`: the gate passes (`passed && rec.FixReview == ""`) and the earlier fixer change is over the caps with `rec.Reviewed != head`.
- If a holder's batch landed the run during that gate, `keepOutOfBatches` returns nil because an outcome is set. The fix review then runs on a landed run, and its approval or rejection is dropped behind the landing.
- This is the same defect as F1, one call site over. The fix helper is not consulted there, so `preVerifyOvertaken` is never set on that path.

**2. LOW — F2/F4 left three lines of the `Finalize` docs stale.**
- `finalize.go:219` says "The merge runs with no lock and the gate only under it". The new lines 230-233 of the same comment say the pre-verify gates with no lock held.
- `finalize.go:240` says "Any other run leads a batch of the queued runs or lands alone", with no exception for a run whose pre-verify stands.
- `finalize.go:527` (the `landUnderLock` doc) says a run whose entry has no outcome leads a batch, with no exception for a run whose pre-verify stands. Step 1d, at `finalize.go:645`, does carry that exception.
- The review named only `docs/overview.md` and `doc.go`. These are the same stale claim in the code's own docs.

**3. LOW — `farmwire/doc.go:97` lists `SwappedFlag` as frozen but not `SlotsFlag`.**
- The fix for F5 pins `SlotsFlag` in `pairing.go` only.
- `restart_linux.go:18` re-execs with the server's own arguments, which carry `-slots`, so `SlotsFlag` crosses builds the same way.
- The set of flags that cross builds through the restart is not fully stated in the package doc.

**4. LOW — `finalize_preverify.go:3` says the pass lands "with no gate under the lock" and stays unqualified.**
- It ignores the `checkGate` task-head condition.
- This sits within the file header the fixer already touched.

**F6 and F3.** Searched, no further members: the condition `fz.preVerified.taskHead == ""` has a single `gatherBatch` call site.

**Throwaway repositories:** none created.

**Tool calls:**
1. `grep` across `*.md` and `*.go` for stale "leads a batch" and "gate under the lock" wording, and for `SlotsFlag`/`SwappedFlag` uses. My context held `doc.go` and `overview.md` but not the other files' sibling lines or the flag's users.
