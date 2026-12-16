```yaml
lens: way-forward
outcome: reported
```

Task: review the plan through the way-forward lens, covering each refusal, stop and recovery end a card adds. Report only.

**BLOCKING: cards 2, 8 and 15, decision versions-and-go-sum: the recovery step cannot give the required state**
- Card 2 fails the module when it requires a version other than lym's. The plan's only dependency step is `go mod tidy`.
- Tidy picks the lowest version that satisfies the dependencies. `fsnotify` v1.9.0 requires `golang.org/x/sys v0.13.0`, and `x/crypto` v0.50.0 requires `x/sys v0.43.0`. The root `go.mod` requires v0.45.0.
- Card 8's tidy therefore writes an indirect `x/sys` that is not lym's version. Card 2's `//lym:watch lymnet/go.mod` guard then fails card 8's own gate, and card 15's again if the version is still below lym's.
- Change: name the step. Run `go get` for each shared module, `golang.org/x/sys` included, at the root's version, then tidy, which keeps a higher version already listed.

Evidence: the `.mod` files of `fsnotify` v1.9.0 and `x/crypto` v0.50.0 in the module cache; `go.mod`, `golang.org/x/sys v0.45.0`.

**BLOCKING: card 4, `tempdir` tests: import cycle**
- The card declares `plan:lymnet/internal/tempdir#TestMain` in package `tempdir`.
- Card 4's own package scan requires that `TestMain` to call `testmain.Main`, and `testmain` imports `tempdir`. Go refuses an in-package test file whose import reaches its own package.
- Change: declare `TestMain` in `lymnet/internal/tempdir_test`. `TestRunDirectories` can stay in-package.

Evidence: `internal/lymtemp/testmain_test.go:1-4` is an external package for this reason.

**BLOCKING: card 22, the guard's fixtures trip the tier purity scan**
- The new `tier0` test holds sources that call `exec.Command`, `exec.CommandContext` and `spawn.Command` as strings. `TestTierPurity_UntaggedTestsSpawnNothing` reads string literals too, and card 21 adds `spawn.Command` to its tokens.
- Every comparable fixture file has an `allowedSpawners` entry. Card 22 does not list `cmd/lym#allowedSpawners`, so `darn-guards` and `finalize` fail.

Evidence: `cmd/lym/tierpurity_test.go`, `allowedSpawners`, such as its entry for `cmd/lym/spawnobservability_test.go`, and `bannedTokens`.

**MEDIUM: decision gates-of-this-run: a known false stop with no way out**
- The plan says the installed tier lint can flag a module test file, and that the finding is false when the test opens with `tiercheck.Require`. It names no step that clears the gate.
- The lint's own way forward is to open each test with `tiergate.Require`, which the module cannot import. A `code-burler-fix` or `darn-write` session cannot get past it that way.
- Change: say to commit the file and run the same gate call again, since the lint diffs from HEAD.

Evidence: `internal/tierlint/lint.go`, `WayForward` and `Lint` (an empty base is HEAD); `internal/gatecli/failurereport.go`, `tierlint.Lint(root, "")`; `gate.yaml`, `lints: [tiers]` on both keys.

**MEDIUM: card 17: an unparsable root `go.mod` has no stated outcome in a derivation**
- `NestedModules` returns an error for such a file. The card says what `deriveTargetSet` does when a nested module cannot be listed, but not what it does with this error.
- If the error propagates, the call is refused with "way forward: re-run the same command", which cannot succeed. Today the same file makes `go list` fail, and the derivation falls back to whole with its reason.
- Change: state that this error falls back to whole, naming the cause.

Evidence: `internal/gatecli/scope.go:411-416`; `internal/impactset/targets.go`, the `go list failed` fallback in `deriveTargetSet`.

**LOW: card 4: `NewRun`'s refusal names no next step**
- A root that is no real directory, or whose mode is not 0700, is refused. The card gives no way forward for the message, and does not say what `run` does when `NewRun` fails.
- Every later test binary of the module would fail the same way until the directory is fixed or removed.
- Change: have the message name the path with "remove it or set its mode to 0700", and have `run` print it and return 1.

Evidence: card 4, the `tempdir` root bullet and the `run` paragraph.

**LOW: card 7: `links.Create`'s refusal names no next step**
- The card refuses a path that already holds anything "as `fslink.CreateFileLink` does". That function's message says to remove the link first, and the card does not carry that text over.

Evidence: `internal/fslink/fslink.go`, `prepareLink`.

**LOW: card 18: a root failure hides the module's result**
- A whole run makes the root's invocation first, and `runInvocations` stops at the first non-zero exit. While any root test fails, no module test runs, and no line says so.
- Recovery still works: fix the root, then run again. The package doc should state this bound.

Evidence: `internal/gatecli/tierrun.go`, `runInvocations` ("stopping at the first non-zero exit").

Further tool calls (2):
- Read the `.mod` files of `x/crypto`, `fsnotify` and `flock`, listed `tools/deploy` and two `doc.go` files, and read the head of `internal/lymtemp/testmain_test.go`. My context lacked the transitive `x/sys` versions and that file's package clause.
- Read `runInvocations` and the lint step in `internal/gatecli/failurereport.go`. My context lacked the stop rule between invocations and the base the tier lint runs against.
