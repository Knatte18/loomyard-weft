```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the code the diff changes. I found no defects in the production code.

Cases run, comparing each with the base code:

| Function / branch | Case | Result |
|---|---|---|
| `factsOfRun` | `runErr` nil; `ErrNotStarted` together with `ErrSetupScreen`; chair `Gate` nil, passed and failed | correct: `NotStarted` is false for a setup screen, and only a failed gate sets the gate facts |
| `concludeHalf`, seat not stopped | error matching both `ErrSeatNotStopped` and `ErrNotStarted` | correct: `shapeShared`, wraps `ErrHalfNotStopped` and the run error, no reads |
| `concludeHalf`, not started | `ErrNotStarted` alone | correct: no error |
| `concludeHalf`, unmet requirements | with and without a fix fan | correct: twill refusal or the `burler: shuttle run` wrap |
| `concludeHalf`, not done | review and fix | correct: review still keeps assist reports, fix reads nothing |
| `concludeHalf`, fork audit | writing fork with a failed gate; nil audit | correct: the violation outranks the gate; a nil audit gives the zero-forks warning |
| `concludeHalf`, failed gate | review with an empty reason; fix | correct: review errors with the findings, fix returns no error |
| `concludeReview`, seat not stopped | `shapeShared` is in neither `switch` case, so it falls through | correct: no join log and no reads; returns `reviewResultOf` with the error, as the base did |
| `concludeReview`, not started and empty shape | each run-error class | correct: same results as the base |
| `concludeReview`, success path | not done; gate failed; accept fails | correct: assist reports copied first, `ForkAudit` set only before accept, partial result returned with the error |
| `concludeFix`, seat not stopped | fix fan set | correct: `Lenses` set, no `Gate`, no audit, no accepted-review read |
| `concludeFix`, success path | not done; audit error; failed gate; changed review file | correct: `Gate` set only when done; `Forks` and `Warnings` set even on an audit error; `ErrReviewChanged` returned with the result |
| `gitQueryError` | git failure with a successful answer; quarry error; 0 results for 0 targets; short answer; `%` in `rev` | correct: same precedence, wrapping and message text as the inline code |
| `Delta` | `CountedAs` empty | correct: no length check |
| `EncloseAt` | quarry error with nil results | correct: the quarry error is reported ahead of the length check |
| `gitRunner.failure` type | typed-nil risk when passed as `GitFailure` | correct: the field is declared `error` (`internal/planglyph/repo.go:71`) |

Findings: none.

Not covered: I did not step through the changed test code, apart from the `TestConcludeHalf` rows.

Tool calls:
1. `grep` for `failure` and `gitQueryError` in `internal/planglyph`: the declared type of the captured git failure was not in my context.
