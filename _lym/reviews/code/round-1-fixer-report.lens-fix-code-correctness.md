```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the F1, F4 and F5 fix code.

**MEDIUM** — `internal/loomshed/raddlefile.go`, `finish`, the new `if !current.PartsReleased` guard (and `raddlestate.go` `PartsReleased`)
- **Summary:** the mark is per run, not per filing, so a second beam filing in the same run skips the release and its tasks stay draft. F1 means they are then never offered either.
- **Path:**
  1. A beam filing releases its parts and sets `parts_released`.
  2. The row halts at `notify` or `end_entry`.
  3. Instead of the resume, the run goes to Raddle-Write (`lym loom goto`), and a new proposal with new slugs is written and approved.
  4. Raddle-File files the new parts draft, calls `CreateBeam`, skips `ReleaseParts` and ends `Done`.
  5. The notice is also skipped, because `NoticeSent` is still set.
- **Evidence:**
  - Nothing clears `parts_released`: neither `sendBack` (`raddlefile.go`) nor the fresh-entry reset (`raddlewrite.go:103-113`) touches it.
  - The slug-taken check (`raddleparser/check.go:636`) refuses only slugs on the board or in the store, so new slugs pass it. I did not trace every other filing check for a refusal of a second filing of the same Sketch.
  - Before the fix, `finish` called `ReleaseParts` with the new slugs, so this path released them.
- **Possible change:** store the filed proposal's hash as the release mark (such as `parts_released_hash`) and skip the release only when it matches the current hash.

No other findings:
- **F1:** `planOffers` has one caller. `config.Path` is the board directory in `moduleBoard` and in the test. A store read error fails the step before any record write. The red run showed the test fails without the filter.
- **F4 otherwise:** a failed state write after the release only repeats the release, which is a no-op. The red run showed the new count fails without the guard.
- **F5:** the new seam entry matches its siblings, and both no-op fillers are in place.

Tool calls:
1. One `grep` and `sed` over `raddleparser` and `raddlewrite.go`, to see whether a second filing is refused and whether any reset clears the mark; my context held neither.

No throwaway repositories created.
