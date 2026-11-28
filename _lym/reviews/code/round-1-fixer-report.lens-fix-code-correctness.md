```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness lens over the fix's change set (stencil re-run rules, `cli.go` help, `scope.go` comment, two new test assertions).

**Findings**

- **LOW**: `contracts/stencils/gatefix/gatefix-body-card.md`, the new per-label re-run list.
  - It has no rule for a `guard tier<N>` run, although `runLabel` (`internal/gatecli/run.go:388-396`) can print that label.
  - A `--gate card` call plans a guard step when `--guards` is passed (`tiers.go:206`, and the row the fix added for F6 pins it).
  - Concrete case: a card call with `--guards` fails a guard test. The report heads it `guard tier0`, no bullet matches it, and the whole call is barred.
  - It only arises on a forced `--guards` call.

I found nothing else wrong in the paths I traced:

- **`vet tier<N>`:** `go vet -tags tier<N>` matches the command `vetStepRun` builds, apart from the tier's env.
- **`build`:** the `build before tier<N>` line goes to stderr, which is what the fixer's report holds.
- **Subtest pattern:** anchoring each level apart works with how Go splits `-run` patterns.
- **New test assertions:** both would fail with their defect in place, assuming `wantArgs` compares the whole invocation list. I did not read it.
- **`cli.go` and `scope.go` text:** both agree with `guardStep: !ownOnly`.

Further tool calls: none.
