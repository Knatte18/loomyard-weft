```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals for F1 and F3–F6 as carried out.

no findings

What I tried:
- **F1:** `FindRunnerCrash` over `out.String()` gave no false positive. The runner-crash closing line is printed only when every failed run is marked as crashed. A shortage followed by a crash carries no crash mark, so the "and in its rerun" wording holds.
- **F3:** The replacement text claims no more than `runBuild` does.
- **F4 and F6:** Both match `build.go`: a timeout sets exit 1, so it is not rerun, and `buildDone` is cleared only on a refused rerun.
- **F5:** The only waits on `rerunDelay` I saw in the parent's search are the tier rerun and the build rerun.

Tool calls:
- One `cat`/`grep`/`sed` call reading `build.go`, `retryTier` in `tierrun.go` and `closing.go`; my context held only search hits for them, and I needed them to check when the crash line prints and when `buildDone` is cleared.

No throwaway repository was created.
