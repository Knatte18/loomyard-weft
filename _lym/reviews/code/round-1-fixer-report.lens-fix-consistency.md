```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 change set against its sibling text.

1. **MEDIUM**: `contracts/stencils/gatefix/gatefix-body-card.md`, the "A failed test of a `tier<N>` run" bullet. The new rule is written for Go only, yet the same list serves C# hubs.
   - The build bullet beside it names "the package or test project", so the list is meant for C# too.
   - A C# failed test takes no `-run '<pattern>'`, and its log holds no `--- PASS:` line, so "count the test as checked only when" that line appears can never be met.
   - `internal/gatecli/failurereport.go` (`renderFailureReport` doc) says "A failure the counter read no package for names its test alone", and `vstestCounter.failures` carry no package. So `<its package>` has nothing to fill it there.
   - The old line also used `-run`. The fix added the `--- PASS:` condition and did not limit any of this to Go.

2. **LOW**: `_lym/landing/summary.md`, `## Tests`. The section lists what the `TestGateTest_Scopes` rows assert, and the F6 additions are missing from it:
   - the vet row now also runs `--gate card` and expects no guard step;
   - the `--gate card` row now also runs `--guards` and expects the guard invocation.

I found no other stale sibling. The help text at `internal/gatecli/cli.go:89`, the `scope.guardStep` comment and the new Merge danger paragraph agree with the code and template text already in context. The grep showed no other statement of the card fixer's re-run rule outside `docs/research`, which I excluded.

Tool calls:
- One `git grep` over `*.go`, `*.md` and `*.yaml` for sibling statements about the guard step and the re-run rule, and for `go vet` in the gatefix and engine stencils, `PATTERN.md` and `template.yaml`. My context lacked a repo-wide view of these twins.
