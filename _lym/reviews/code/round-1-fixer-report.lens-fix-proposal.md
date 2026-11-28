```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review proposals the fixer carried out as proposed (F1, F3–F7, and the parts of F2 taken as proposed).

**MEDIUM: `contracts/stencils/gatefix/gatefix-body-card.md`, the "A failed test of a `tier<N>` run" bullet (F1's proposal)**

The prescribed re-run only works for Go, but the same card fixer prompt serves hubs with the dotnet scoper.
- **Concrete case:** on a dotnet hub, a red card call reports a failed C# test. The fixer is told to run `lym gate test --tier <N> <its package> -- -run '<pattern>'`.
  - `-run` is not a `dotnet test` filter; `--filter` is.
  - A VSTest failure carries no package to put in `<its package>`.
  - The log holds no `--- PASS:` line, so the test can never be counted as checked.
  - The prompt also bars the whole call, so the fixer has no working re-check.
- **Evidence:**
  - `internal/gatecli/counters.go`, the `vstestCounter.failures` comment: "every failed test in the order its result line came, with no package".
  - `internal/gatecli/tiers.go`, `takeCallerFilters`: dotnet filtering is `--filter`.
  - `internal/gateslot/template.yaml:29`: the card key's `fixer` is set whatever the scoper.
  - The new `build` bullet itself says "package or test project", so the prompt expects dotnet hubs.
- The earlier one-line form also used `-run`. The fix expanded it into a Go-only procedure and left it that way.

No findings on F3, F4, F5, F6 or F7, or on the package-level and lint bullets from F2.

Checked in passing, outside my lens: the shell guard denies `-tags tier2/tier3` only for `go test`, so the `go vet -tags tier<N>` re-run is not refused by that rule.

Tool calls:
- `grep` over the shell guard packages for tier and vet rules: my context lacked the guard's code.
- `sed` of `internal/shellguard/rows.go` lines 690–730: my context lacked the raw-go deny pattern.
