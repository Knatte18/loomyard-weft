```yaml
lens: fix-way-forward
outcome: reported
```

fix-way-forward lens: four findings on the ways forward and checks the fix added.

1. **MEDIUM.** D9, the sentence "Such a step sets the fresh-start wait below its hold, so a start misread as fresh refuses and the step fails". This holds for the step where a re-exec takes a released lock, but not for the step where another dobby rewrites the record.
   - In the rewrite step the lock is held for the whole run, so refusing is already the expected outcome.
   - A start misread as fresh would also refuse and post no notice (`loop.go:406-411` posts only when `reexec`).
   - The step's one assertion, that no notice is posted, then passes, so it does not fail as the sentence claims.
   - That step needs another check that it read as a re-exec, or the sentence should apply only to the release steps.

2. **MEDIUM.** D9 acceptance criterion, "no test in `internal/dobbyengine` sets a lock wait, or holds a lock, longer than 500 ms". A correct flow can fail it.
   - The refusal steps hold the lock through `holdLoopLock`, which releases only at test end (`loop_test.go:707`, `:717` `t.Cleanup(func() { _ = held.Release() })`).
   - In one loop flow with several steps, that hold lasts as long as the whole flow, which can pass 500 ms.
   - D9 does not say each step releases its hold before the next step runs. Without that, the bound cannot be met or checked.

3. **MEDIUM.** D9 criterion, "a lock test sleeps only for such a hold", against the step D9 keeps where another dobby rewrites the record.
   - That step sleeps before it rewrites the record (today `loop_test.go:447`, `time.Sleep(500 * time.Millisecond)` then `UpdateState`). This sleep is a delay before a write, not a lock hold.
   - The criterion read word for word therefore rules out the step D9 requires.

4. **MEDIUM.** D10, "the description names that run's `calls` entry … beside the gate command the run took, which names the package and no test filter". The writer of the change description may not be able to do this.
   - The `package_costs` `latest` entry carries `host` and `measured` and no `call_id`. The dobbyengine row read shows `"host":"septim","measured":"2026-12-19T14:29:34…"`.
   - A `calls` entry carries `call_id`, `gate_key`, counts, `slug` and `start`, and no command.
   - So D10 names no way to link the row to a call (for example by host and by `measured` against `start`).
   - The command a run took can only be named when the writer's own session ran it. Nothing records the command of a run started elsewhere, such as a finalize run.

Tool calls:
- Read `loop_test.go:706-721`: `holdLoopLock`'s release point, which my context did not hold.
- `lym gate report | jq` (failed jq filter, then a corrected one): the fields of a `package_costs` entry, which my context did not hold. It held only the fields of a `calls` entry.

I created no throwaway repositories.
