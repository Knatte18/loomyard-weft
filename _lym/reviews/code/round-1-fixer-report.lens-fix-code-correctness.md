```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check that the fixer's code changes are correct (empty kind on an unrecorded stop, reordered error text, dead-loop detail).

no findings

What I traced:
- **`runLoop` error stop with a corrupt status file.**
  - `WriteFailedStop` fails, so `unrecorded` is true and `transient` is "".
  - The step map's `kind` and `transient` become "". The step record on disk was read before this, so it keeps its kind.
  - `stepUntilStop`'s read of `res.full["kind"]` (loop.go:477) runs earlier, so the change does not affect it.
  - If `res.full` is nil, `kind` is missing from the envelope and a Go reader decodes it as "". `decideDrive` then hands the stop back.
- **`runLoop` interrupted stop.**
  - The `kind` is cleared after the record from `interruptedRecord` is written to disk, so the stored record keeps `interrupted` as the review asked.
  - A stop from a failed status read (`res.statusStop`) never writes, so it keeps its kind. That is correct.
- **`loopExitStop`.**
  - If the write fails and also reports busy, the busy branch replaces Detail and step. That is harmless.
  - Otherwise Detail is "error: …\n" followed by the original detail, and the friction hook still gets the original detail.
  - `step["kind"]` is set to "" before `output.ErrFields`.
- **Other readers of an empty kind.**
  - `decideDrive` hands it back (driverules.go:291).
  - `arbiterstop.Eligibility` skips its kind switch and refuses on state `running`, `failed` or empty. So no reader re-launches the stop.
- **Tests.** The fixer's red-check gate run showed both new `kind` assertions failing with the assignments removed. The new `wantSuffix` strings would fail against the old order.

Tool calls:
1. grep for readers of `KindInterrupted` and `["kind"]` outside tests, to find every reader of the envelope kind. My context only held driverules.go:283-300.
2. `arbiterstop.go:85-125`, to see how the arbiter treats a stop with no kind. It was not in my context.
3. `arbiterstop.go:125-175`, the state rules the no-kind case falls through to. Also not in my context.

I created no throwaway repositories.
