# Lens review

Every lens fork returned a report: coverage, row-validity, forced-edits, guard-reach and way-forward.
No finding was disputed.
A finding several lenses raised has one line naming each of them.

- coverage, row-validity, forced-edits, guard-reach, way-forward — BLOCKING — card 22, the guard's fixture sources trip the tier purity scan — fixed as proposed: card 22 edits `cmd/lym#allowedSpawners` with an entry for the test's file.
- row-validity, forced-edits, guard-reach, way-forward — BLOCKING — card 4, `tempdir`'s in-package `TestMain` closes an import cycle — fixed as proposed: the handle is `lymnet/internal/tempdir_test#TestMain`, and `TestRunDirectories` stays in-package.
- row-validity, forced-edits, way-forward (BLOCKING), guard-reach (MEDIUM) — cards 2, 8 and 15 and `versions-and-go-sum`, a plain tidy writes `golang.org/x/sys` below lym's version — fixed as proposed: the decision and cards 8 and 15 run one `go get` at lym's versions, indirect modules included, before tidy, and card 2 says indirect lines count and names that fix.
- coverage, guard-reach — MEDIUM — card 22, encoding together with `records.WriteFile` passes the JSON row — fixed as proposed: the row counts `records.WriteFile`, and `allowedNetworkEncoders` admits `policy.go` and, since it has the same shape, `offer.go`, each with its reason.
- coverage — MEDIUM — cards 21 and 23, the tree-sitter link guard does not cover the module — fixed as the finding left open, since it proposed no change: card 2's guard refuses a requirement of quarry or a tree-sitter module, without which no module test binary can link a grammar, and card 23 says why the link guard stays on the root.
- coverage — MEDIUM — card 21, every lym kit may import the module's test support, unrecorded — fixed: the exemption is `internal/testkit/farmkit` alone, and the overview records it as the decision `farmkit-imports-the-module-kit`, ended by `lymnet-farm-layer`.
- coverage — MEDIUM — card 4, no test asserts what the test main sets in the environment — fixed as proposed: `TestTheRunIsCutOffFromTheOperatorsFiles` reads the live environment.
- coverage — MEDIUM — card 19, a nested module recorded whole through carried packages is untested — fixed: the new `greenCarrySteps` step reaches the nested whole entry through a narrowed pass and then the rest.
- coverage — LOW — `PATTERN-network-module` is not handed on — fixed: the overview says it falls to the part whose record declares it; the record names no part, so none is named.
- row-validity — MEDIUM — card 18, the flow step cannot show the `withRerootedTargets` change — fixed as proposed: the step runs `./lib ./nested` and checks each invocation.
- row-validity — MEDIUM — card 19, the step cannot tell the recorded base from the merge base — fixed as proposed: the step commits on the pair, and the derivation line must name that commit.
- row-validity — MEDIUM — card 11, the escape check of `TestInstall` can look at an empty directory — fixed as proposed: each builder takes one directory once.
- row-validity — LOW — card 14, the mirror's symlink row repeats `TestHolds` — fixed as proposed: the row is dropped, and the card names the covering test.
- row-validity — LOW — card 24, the `lymnet/` row repeats `UnlistedPastCap` — fixed as proposed: the row and its target are dropped.
- row-validity, forced-edits — LOW — card 6, the undefined-flag child leaves its run directory — fixed as proposed by row-validity: the failing child gets a positional argument.
- row-validity — LOW — card 17, the new derivation step's setup is unstated — fixed as proposed: the step commits the module and its replace line and takes that commit as its base.
- row-validity — LOW — card 1, the recorder implements three methods only — fixed as proposed: the card names the three calls `tiercheck.Require` may make.
- forced-edits — LOW — card 19, `internal/gatecore` comments become false — fixed as proposed: the four members are edited, comments alone.
- forced-edits — LOW — card 10, the overview calls `internal/lymdirs` a zero-import leaf — fixed as proposed: card 10 edits that line.
- forced-edits — LOW — card 3, `pattern/PATTERN-lym-files.md` describes the two scans without the module's owners — fixed as proposed: card 3 edits both sections.
- forced-edits — LOW — card 20, three more places speak of one `go.sum` — fixed as proposed: `DependenciesGoSum`, `LeaseRequest` and `docs/languages.md` are edited, and the seam test of `LeaseRequest` is listed under `Uses`.
- forced-edits — LOW — card 1, the tier lint's texts name only `tiergate.Require` — fixed differently: `WayForward` and the package doc name `tiercheck.Require` too, while `FileFailure`'s per-file lines stay, since `internal/tierlint/lint_integration_test.go` pins their exact text and `WayForward` closes every finding that prints them.
- guard-reach, way-forward — MEDIUM — card 17, a root `go.mod` that does not parse has no stated outcome in a derivation — fixed as proposed: it falls back to whole, naming the cause.
- guard-reach — LOW — card 18, an absolute path into a nested module is not split — fixed as proposed: `splitNestedTargets` takes the root and splits it, with a row for it.
- guard-reach — LOW — card 3, the module's kit has no unqualified call to admit — fixed as proposed: `testMainKitOf` returns no own directory for the module, and the row for it is dropped.
- guard-reach — LOW — card 4, a run directory's path can be the prefix of another's — fixed as proposed: the match needs the path's end or a separator after it.
- way-forward — MEDIUM — `gates-of-this-run`, the false tier lint finding has no way past it — fixed as proposed: the decision says to commit the file and run the same call again.
- way-forward — LOW — card 4, `NewRun`'s refusal names no next step — fixed as proposed: the error names the path and the fix, and `run` prints it and returns 1.
- way-forward — LOW — card 7, `links.Create`'s refusal names no next step — fixed as proposed: the error says to remove what is there first.
- way-forward — LOW — card 18, a root failure leaves the nested modules unrun — fixed as proposed: the package doc states the bound.
