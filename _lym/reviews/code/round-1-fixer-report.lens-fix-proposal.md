```yaml
lens: fix-proposal
outcome: reported
```

No findings against the fixer's carried-out proposals. I built a case for each of F1–F7 and none held:

- **F1:** `onRerunHost` reads the same baseline (`baselineOf` at the run's tier) that `overruns` judged the re-run against, so the two cannot disagree. A re-run on another machine with no CPU baseline still leaves the rise standing, and the `kiln` row pins that. A re-run on another machine is never marked loaded, because `hostBusy` is 0 off this machine. A CPU factor of 0 produces no CPU rises, so the new branch is never reached.
- **F2:** The new bullet's "the gate's own machine" matches where `hostBusy` is set, which is only for a local re-run (`again.record.Host == ""`).
- **F3:** `FixtureDirsOf(ScopeGoPackages)` is empty on a non-Go hub, so the fixture check is inert there. On a Go hub, a `testdata` segment lifted to its owning package only ever marks that same directory's `touchedTests`, and `touchedDirs` marks the same directory as touched. A `testdata` directory that is not under a Go package marks only the owning directory above it, which is harmless.
- **F4:** The `template.yaml` change is a comment only. `config.go:59-60` and `doc.go:222` state the factor contract without a "fails on rise" claim, so the loaded-host exception contradicts neither.
- **F6:** `risesWithout` matches by `Measure` and keeps the order of `overrun.Rises`. When `confirmed` returns early (no re-run, void re-run, or no costed re-run), `finding.Rises` equals `overrun.Rises`, so the cleared set is empty and no false "came in within it" notice prints.
- **F7:** The extra baseline condition leaves whole baselines unchanged, including a baseline of 0. A baseline that never reads as non-zero within 6 decimals falls through to `-1`, the shortest exact form. The existing 2.3 and 3.46 rows keep their decimals, since their baselines read non-zero at the digits they already used.

The fork made no changes and created no throwaway repositories.

Tool calls made:
1. `grep -rln package_cpu_factor` over the repo (minus `.lym`, `_lym` and `.git`): my context lacked the list of other files that quote the key's contract, for a stale-text check.
2. `grep -n -B2 -A3` for `package_cpu_factor` and `PackageCPUFactor` in `internal/gateslot/doc.go` and `config.go`: my context lacked the wording of those two files, to check they do not contradict the loaded-host exception.
