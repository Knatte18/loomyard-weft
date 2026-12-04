```yaml
lens: code-affected-set
outcome: reported
```

My task was the code-affected-set lens: for each change in the diff, find what calls, reads, asserts or documents it, and check whether the diff leaves any of it wrong.

**Per change, the set I found:**

- **farmserve drops `GOTMPDIR` and leaves `runSettings`' temp argument unused.** Covered.
  - Interface `internal/farmserve/language.go:30`: its doc says "home and temp are the run's own", which is still true for the signature `dotnet.go:65` uses.
  - Caller `runner.go:142`: unchanged, still passes temp, and `homeSettings` still sets `TMPDIR`.
  - Tests: `language_test.go` gains an `unset` assertion. `runner_integration_linux_test.go` now asserts `GOTMPDIR` is absent and no longer expects it set.
  - Package doc `internal/farmserve/doc.go:251-252`: updated.
  - `tools/machinecost/newbinary.go:96`: sets its own `GOTMPDIR` for a local build tool, so it is not a farm consumer.
  - `docs/research/gate/septim-farm-study.md:229`: lists `GOTMPDIR` among the farm's temp locations. That study is a dated measurement report, `status: acted-on`, so it is exempt and does not need to change. The row's "Both in the tmpfs" still holds, because `TMPDIR` is in the run's tmpfs.
  - `docs/research/platform/landlock-area-2026-11-23.md:103,199`: covers the local hub sandbox, not the farm.
  - No spec, stencil, `PATTERN.md` or `pattern/` file names `GOTMPDIR`. `pattern/PATTERN-gate-farm.md` has no temp-dir wording.
- **gaterun: a cancel with no handle yet now kills the child's process group.** Covered.
  - `RunTiedChild`'s doc, "A cancelled context kills the child's whole tree", now holds in the race as well.
  - Nothing else quotes the old line "kills the child alone". `internal/proc/tied.go:37` is about the default `CommandContext` Cancel and is unaffected.
  - Callees `proc.KillTree` and `proc.StartTime` are unchanged. `StartTied`'s doc still matches, since it keeps a Cancel the caller set.
- **proc: `testMemoryCap` goes from 128 MB to 256 MB, and children run with `GOMAXPROCS=2`.** Covered.
  - Every user in `memorycap_linux_test.go` (lines 49, 70, 95, 142, 240, 260, 283, 321, 368, 389, 413) and `processscope_linux_test.go` (lines 52–113) either compares `memory.max` against the constant itself or runs the 384 MB over-cap hog. That hog is still above 256 MB.
  - `memoryHog` is shared, so `GOMAXPROCS=2` reaches every over-cap user, which only lowers the child's baseline.
  - No doc quotes 128 MB. `cmd/testtiming/resources_test.go:89` uses `128 << 20` as an unrelated `peakBytes` fixture.
- **testcover: `standInMemoryLimit` is 256 MB, and the stand-in runs with `GOMAXPROCS=2`.** Covered.
  - `RunAlone`'s classifier (`runner.go:95`) is unchanged.
  - The rows' comment changed from "three times the limit" to "more than the limit", so it still matches the 384 MB hoard (`testmain_test.go:42`).
  - The `GOMAXPROCS` setting also reaches the other stand-in rows, which do not depend on thread count.
  - `testcover/doc.go:15-17` names no figure.
- **Rubric checks:**
  - "Commit messages and departures": none of the three commits has a `Pattern-Departure:` trailer. The farmserve commit's `Root-Cause:` names the setting the diff removes.
  - "Declared PATTERN changes landed": the directive declares no PATTERN changes, so there is nothing to check.
  - "Stencil wording": the diff changes no stencil.

**Findings:** none.

**Tool calls:**
1. A grep for `GOTMPDIR` in the specs, stencils and pattern files, for `runSettings` callers, for 128 MB figures, and for the old cancel wording. My context had no search of specs, stencils or callers.
2. A read of the `language.go` interface doc, plus greps of `pattern/PATTERN-gate-farm.md` for temp wording and of non-research docs for `GOTMPDIR`. My context lacked the interface contract and the farm pattern's temp wording.

I created no throwaway repositories.
