# Go-kind literal exemptions still reached on a non-Go hub

`go-kind-literal-reach` · Task · enhancement, parsers, gate, dotnet · starting · Worktree-Create

Depends on: [`language-literal-sweep`](design-language-literal-sweep.md)

## Seen (darn writer of language-literal-sweep, 2026-12-05)

The literal scan exempts these as code behind a go kind, but each is reached on a python or dotnet hub without the kind chosen:

- `planparser.CheckExportName` (`internal/planparser/exportname.go`) builds an empty plan, which names the absent plan language `go`, so the parts check judges a `.go` unit on every hub (`internal/partsparser/check.go`).
- `unitDir` in `internal/planparser/targetdirs.go` sets `NamesGo` from a `.go` extension for every plan language; `CardTargetDirs` reaches it from `internal/batcher/dag.go` and `internal/batcher/estimate.go`.
- `classifyAmbiguity` in `internal/planglyph/buildenv.go` checks `.go` files from `create.go`, `handle.go`, `donecheck.go`, `resolve.go` and `plangate.go`'s `partitionedAnswers`, ahead of any plan-kind check. It falls back to not-partitioned for a non-Go file, so a csharp plan sees no wrong answer, only a Go literal outside its kind.
- `impactset.HoldsTierTest` and `impactset.TestsUseLymBinary` read `_test.go` files from `internal/gatecli/tierrun.go` and `farmattempt.go` whenever a tier command holds `{test_targets}` or sets `PrebuiltLym`, a config choice rather than the go-packages kind.

Each should read its language through the plan's or the hub's row, or sit behind the kind it is exempt for.

## Ruling that deferred this

The arbiter of run language-literal-sweep ruled finding F2 of round 1 at Code-Bouncer:
the goal's go-kind bullet ends at the check and its report in the change description, and the four sites reached outside their kind stay exempt in that change.
This task is the follow-up the run did not wait on.
