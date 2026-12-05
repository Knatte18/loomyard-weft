```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what each change in the diff forces outside the lines it touches.

**Per change, the set found:**

- **`Deps.TrimBuildCache`, the new seam** (`internal/dobbyengine/loop.go:244`): covered.
  - The only wiring is `internal/beamcli/dobbydeps.go` `hubDobbyDepsStarting`, prime only, through `dobbyprime.go` `hubCacheTrim`.
  - It is documented in the dobbyengine `doc.go` and the beamcli `doc.go:291`.
  - Other `Deps` builders leave it nil, which trims nothing.
  - The dobbyengine import allowlist (`internal/dobbyengine/seam_enforcement_test.go:31`) already admits `logger`, the only new import beyond stdlib.
- **`State.CacheTrim`, the new JSON key `cache_trim`** (`internal/dobbyengine/state.go:71`): covered.
  - It is written only through `UpdateState` and read through `ReadState`, so PATTERN-tolerant-records holds.
  - `docs/research/loom/lym-state-map-2026-11-15.md:154` lists the dobby state's keys without it, but that is a dated report (its preamble has `date: 2026-11-15`, `status: acted-on`), so it is exempt.
- **`countLandings` now sets the landing mark** (`internal/dobbyengine/tidy.go:194`): covered.
  - Its doc comment is updated.
  - `tidy_test.go` drives `countLandings`; the added field breaks none of its assertions.
- **`stepFailed` wording changed from "intake or triage" to "dobby step"** (`internal/dobbyengine/intake.go:245-250`): covered.
  - A grep finds no test, doc or fixture asserting the old text.
  - The callers in `intake.go`, `triage.go` and `loop.go` all fit the general wording.
- **The `UpkeepCall` body moved to `hubUpkeepCall`**: covered.
  - Behaviour is unchanged.
  - The dropped inline comment's reason is now in the new function's doc comment (`dobbyprime.go:17-18`).
- **The file-length ratchet entry 1596 → 1587** (`cmd/lym/filelength_test.go:31`): covered; `wc -l` gives 1587.
- **The `docs/overview.md` buildcache tree line**: covered.
  - The cleanup paragraph (`docs/overview.md:894`) stays true.
- **The dobby's described duties in `docs/overview.md`**: not covered.
  - The dobbyengine tree line (`docs/overview.md:306`) and the beam/dobby paragraph (`docs/overview.md:931-936`) list what the prime's dobby does, and neither names the trim.
- **The `buildcache` error's way forward "re-run lym cleanup"** (`internal/buildcache/buildcache.go`, `trimGoCache`): covered; that way forward still works now that the dobby also runs the trim.
- **The dobbyengine `doc.go` step list and the `tick` doc comment**: updated in the diff.
  - Whether "on every tick whatever else is held" is true is the correctness lens's question, not this one's.
- **The repository's own rules**:
  - No hard-coded language: the scoper is passed to buildcache's table.
  - The intervals are named constants.
  - The `go env` spawn is logged inside buildcache (PATTERN-child-processes).
  - The test carries `tiergate.Require`.
  - No new file is over the length cap.
  - No PATTERN rule is broken.
- **Declared PATTERN changes**: the directive declares none, so there is nothing to check.
- **Commit messages and departures**: `1ec411f77` has no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. Its text matches the diff.

**Findings:**

1. LOW, consistency, `docs/overview.md:306` and `docs/overview.md:931-936`: the overview's accounts of what dobby does still leave out the prime dobby's daily and after-landing build cache trim. Only the `internal/buildcache/` tree line (`docs/overview.md:317`) names it. Evidence: the `docs/overview.md` lines 306 and 931-936 read in context. Fix: add the trim to the clause on the prime's dobby in both places.

**Tool calls:**

1. A grep for the old and new `stepFailed` text, the `wc -l` of `dobbydeps.go`, and the readers of the state record's keys: the context lacked any search for assertions on the changed message and key, and the actual line count.
2. A grep of the dobbyengine `doc.go` for state-record and once-per-episode lines, and for tests holding the import allowlist: the context lacked the allowlist test and the doc's other step lines.
3. A read of the allowlist entries in `seam_enforcement_test.go`, the `doc.go` lines 30-45, and the state map's dobby row and preamble: the context lacked whether `logger` is allowed and whether the state map is a dated report.

I created no throwaway repository.
