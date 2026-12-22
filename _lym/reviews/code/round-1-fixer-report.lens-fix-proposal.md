```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals that the fixer carried out as proposed (F1, F2 and F4–F10).

Findings:

1. **MEDIUM.** `_lym/landing/summary.md`, `## To check by hand` (F5): "The tests of `internal/boardcli` and `contracts/specs` pass" does not hold.
   - The fixer's `--guards` run had `tier0 targets`, `tier0 vet`, `tier0 guard` and `tier1 guard` steps, and no `tier1 targets` step.
   - `tier0 targets` reported `skipped 4`.
   - `internal/boardcli` has four `tiergate.Require(t, 1)` sites: `cli_test.go:110`, `accountlisting_integration_test.go:27`, `open_linux_integration_test.go:43` and `triagestart_integration_test.go:62`. That matches the four skips, by inference from the count.
   - These tests drive the CLI whose help text changed, and nothing in this round shows they ran.
   - "The other tests of the repository were not run" is also inexact: the guard step ran replay tests in `battencli`, `creelcli`, `landingshed`, `loomcli` and `tendercli`.
   - Either run tier 1 on `./internal/boardcli`, or say that only its tier-0 and guard tests ran.

2. **LOW.** `internal/boardcli/cli.go`, the usage of `list --text` (F6): "its P0 row is the root project…" reads as if the row is always printed. `internal/boardcli/doc.go:44` says it appears only without `--label` or `--project`, so `list --text --label bug` prints no P0 row. Adding "without --label or --project" to the clause fixes it on the same source line.

I found nothing that breaks in F1, F2, F4 or F7–F10.

Tool calls (2 of 6):
- Grep of the draft-offer stencil, `board-policy-tasks-spec.md`, the `tiergate`/build tags in the `boardcli` and `specs` tests, and stencils that ask for docs. My context lacked the wait rules in those two files, the test tiers and where docs are asked for.
- Grep of `loom-plan-spec.md` and `loom-plan-checks-spec.md` for the docs duty of planned tasks, to check F7's "builder documents the result" deletion for non-darn tasks. My context held only the darn fragment. `doc-go-unlisted` and `Prosa` cards cover it, so there is no finding.

I created no throwaway repository.
