```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set lens over the fixer's change set (check that each set-shaped finding is covered in full).

**Findings left unchecked:** F6. Its premise names two behaviours (the vet step and a forced `--guards` step under `--gate card`), and the added assertions cover both, so I ran no search for it. F7 got only the `git diff --stat` check below, and I did not re-read the prompt hunks.

**Findings**

1. **LOW.** Changed text: `contracts/stencils/gatefix/gatefix-body-card.md`, the new per-label re-run list ("The report heads each failed run with its label … and the label decides the re-run").
   - The list has no bullet for the `guard tier<N>` label, so it does not cover every label the report can print.
   - Evidence: `runLabel` (`internal/gatecli/run.go`) returns `"guard " + tierName(run.number)`, and a failed run takes that label in the report (`failurereport.go:80`).
   - Reach is narrow. A `--gate card` call plans a guard step only when `--guards` is passed (`scope.go` sets `guardStep: !ownOnly`; `tiers.go:206` still honours `request.guards`).
   - A failure there is a named test, so the failed-test bullet would work if it also named `guard tier<N>`. As written it says "A failed test of a `tier<N>` run".

**Sets that are covered**
- **F2:** the other labels from the search (`tier<N>`, `vet tier<N>`, `build`, `lint comments`, `lint pattern`) each have a re-run. A tier failure that names no package, such as a stray-file or timeout cause, falls under the "names no failing package" line.
- **F4 and F5:** I found no other help text, field comment, package doc or `PATTERN` line that still says a `--gate card` scope plans a guard step. The "Guard step" section of `doc.go` and `PATTERN-test-speed.md:126` already state the exception.
- **F1 and F3:** the stencil is the only place under `contracts/stencils` or `internal` markdown that my search found with this `-run` re-run form.
- **F7:** the changed prompts in the diff are the card fixer, the Weaver batch template and the Webster implementer. The widened blast radius names all three.

**Tool calls** (5)
- Grep for guard-step claims across code, stencils and patterns: my context held only the files the fixer had opened.
- Grep for failed-run labels, plus `run.go:340-400`: my context lacked `runLabel` and the other places that build a failed run.
- Grep for sibling `-run` re-run forms in stencils: my context did not show that search over all stencils.
- `doc.go` passages on scopes and the guard step: my context had not read `doc.go`.
- `git diff --stat` over contracts, patterns and gateslot: my context lacked the list of changed prompts.
