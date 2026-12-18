```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced the diff's changes to the board entry's goal points and to the record's `Added after Discussion` entry.

**Per change**

- **C1** — `compile` now passes `-buildvcs=false` (`internal/testkit/lymbin/lymbin.go:95`).
  Traces to G1 and A1.
- **C2** — new comment sentences in the package doc (`lymbin.go:8`) and in `compile`'s doc (`lymbin.go:80-81`).
  They are forced by C1, since the docs state what the build does.
- **C3** — the subtest is renamed to "…that stamps no VCS information" and asserts that `buildinfo.ReadFile` shows no `vcs*` setting (`lymbin_integration_test.go:105-120`).
  Traces to A1, the regression guard on the built binary's build info.

**Per decision**

- **G1** — build lym's test binaries with `-buildvcs=false`, or the same VCS setting on every host, so a farm run counts what a local run counts.
  Built by C1.
  The prebuilt path in `cmd/testtiming/prebuild.go:41` still builds with the default VCS setting.
  I don't count that as a gap: it builds outside the test binary, so costkit does not count its git starts in the package's cost, and A1 narrows the fix to lymbin's `go build`.
- **G2** — lower the raised baseline back to the counts a farm run and a local run share.
  No change in the committed diff builds it.
  The baseline lives at `_bolt/.lym/gate/package-baselines.json`, outside this repository's tree.
  Its lymbin entry, at line 6259 of that file, holds a `raise` entry for slug `farm-vcs-stamp-cost-split` whose reason reads "reset the earlier raise to the landing's measurement".
  So the gate's raise mechanism carries G2 outside the diff, and `summary.md:20` states the same.
  The committed diff cannot change that file, so this is no diff finding.
- **A1** — the fix passes `-buildvcs=false` in lymbin's build of `./cmd/lym`; the regression guard is a build-info assertion of no vcs setting; no red-first proof is needed.
  Built by C1 and C3.

**Findings:** none. No change lacks a decision, and every decision that a committed diff can carry is built.

No tool calls made. No throwaway repository created.
