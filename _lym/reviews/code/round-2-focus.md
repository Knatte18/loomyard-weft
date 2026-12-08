---
round: 2
focus:
  - "In `internal/gatecli/scope.go#narrowTiersByDir` and the run planning in `internal/gatecli/tiers.go`, what does a `diff_only` tier run when its narrowed share selects no test, with and without `shared_build`, under the dotnet, python, typescript and go scopers? Do the computed, `--base` and `--card` forms keep their intended rule?"
  - "Does a .NET narrowed run that builds and discovers no test pass or fail its tier? Read the vstest counter's zero-test path."
  - "Which `--gate` keys of scope all (`finalize`, `webster`, `adopt`, `parent-align`) does the low-risk move in `internal/gatecli/scope.go#diffOnlyRisk` reach, and does that match the task's settled scope?"
  - "On a change ranked high under `gate.risk`, do Finalize's `--diff` and `--tier0-base` calls (`internal/landingshed/finalize.go`, `changeTrustsNarrowing`) run every landing tier whole? Check the wiring of the dependency that decides it."
  - "Do `internal/gateslot/template.yaml`, the `lym gate test` help in `internal/gatecli/cli.go`, the doc comments in `internal/gatecli/scope.go` and `_lym/landing/summary.md` describe the empty-share, low-risk and high-risk behaviour as the code does it?"
  - "Are the gate key names (`diff_only`, `gates`, `scoper`) each declared once and referenced everywhere across `internal/gateslot` and `internal/gatecli`?"
  - "Does `internal/gateslot/reinterpret.go#FlagDiffOnlyNarrowing` flag exactly the config values whose meaning changed, by scoper and by presence of a `diff_only` tier?"
---
