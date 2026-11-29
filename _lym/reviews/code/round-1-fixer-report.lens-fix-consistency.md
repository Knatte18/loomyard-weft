```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the fix's change set agrees with its surroundings (fix-consistency lens).

1. **MEDIUM**: `Tail` contract in `internal/runplan/verifyparse.go`. `VerifyFailure.Tail` is documented as "the last lines of the identity's output", and `RenderVerifyGateFindings` calls it the "output tail". Report-derived identities now carry the opposite end.
   - `gatecli/counters.go` keeps a failure's *first* `failureLines` (8) lines, "the failure's first printed lines", trimmed.
   - `renderFailureReport` further caps each line at 300 bytes, and ParseVerifyRun's `capTail(r.Lines)` copies those lines.
   - The field comment was left unchanged. Readers of `Tail` get at most the head 8 lines (`failuretrace.Locations`, the fixer findings through `writeFailingIdentities` and `failuresSection`), so locations deeper in a panic stack are not there.

2. **LOW**: new ParseVerifyRun comment, "The rest of output is read as go test prints it, one package after another, only when there is no report or the report may leave a failure out".
   - "The rest of output" is wrong in both cases. With no report the whole output is read. With an incomplete report `parseGoTestOutput(lines)` also reads the whole output, report included, and filters by package.
   - The sentence should say "Otherwise, and also when the report may leave a failure out, the output is read…".

3. **LOW**: `_lym/landing/summary.md`, Open risks.
   - It omits a case the new code creates. When a cut report names some of a package's failures, that package is in `reportedPackages`, so its failures below the cut are dropped and the positional read does not restore them.
   - The listed risk covers only a named failed test hiding a crash. "for the packages the report does not name" states the behaviour but not the loss.

I saw no stale twin in `gatecli/doc.go`, `gateslot/doc.go` or the fixture comments, going by grep hits and the context already shown; I did not read the `doc.go` sections themselves.

Tool calls:
- `grep` over `doc.go` and `*.md` files for descriptions of the failure report and the parser: my context had not shown which docs describe them.
