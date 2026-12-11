```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points.

**Goal points (decision record alone; the record has no `Added after Discussion` entries)**
- G1 `docs/tenter-network.md` with its block, setup steps and statements (D1). Built by C1.
- G2 the page's tier0 test in the new test-only package `internal/tenternetdoc`, loading through `tenter.ParsePolicy`. Built by C3.
- G3 gitkit's `url.*` drop. Built by C4.
- G4 the intake close refusal. Built by C5.
- G5 the import's skipped close. Built by C5.
- G6 the stencil's close steps. Built by C6.
- G7 Finalize's halting refusal: a non-transient `HaltKind`, a Deps field, and loomcli's landingdeps.go wiring. Built by C7.
- G8 `lym selfreport create` refusing inside a tent (D9). Built by C8.
- G9 the D10 note in `closed-area`. This is outside the diff: `lym board list --project closed-area` shows the note `tented-codex-route`, filed 2026-12-11T14:15:48Z. Built.
- Exclusion: "D1 whole but the overview rows". C2 breaks it.

**Changes**
- C1 `docs/tenter-network.md` (new) traces to G1.
- C2 `docs/overview.md:768-771` adds four lines: a pointer to the network page and the tented refusals. It traces to none, because the entry leaves D1's overview rows out. No traced change forces it, and no `Pattern-Departure:` trailer explains it.
- C3 `internal/tenternetdoc` (`doc.go`, `tenternetdoc_test.go`, `testmain_test.go`) traces to G2.
- C4 `internal/gitkit/hermetic.go` (rename to `dropTransportKeysFromConfigEnvList`, `transportKeyPrefixes`, comment) and `gitkit_test.go` trace to G3. The rewrap commit 2706a73 only touches comments on the changed lines, so G3 forces it.
- C5 traces to G4 and G5: `internal/boardcli/intake.go` (`tentedCloseRefusal`, the tented branches in `intakeClose` and `intakeImport`, help text), `intakestart.go` (the `tented` field), `doc.go`, and `intake_test.go` rows. The doc, help and test edits are forced by those changes.
- C6 `contracts/stencils/beam/beam-template-intake.md:52-54` traces to G6.
- C7 traces to G7: `internal/landingshed/handback.go` (`HaltTented`), `deps.go` (`Tented`), `finalize_pr.go` (`tentedHalt` at the reopen, drop-record and `mergeOnGitHub` sites), `doc.go`, `finalize_pr_test.go` rows, and `internal/loomcli/landingdeps.go` (`Tented: tenting.Inside`). `wiring_seams_test.go` is forced by the new Deps field and carries a `Loosened-Check:` trailer.
- C8 `internal/selfreportcli/cli.go` (`tentedRefusal`, the check in `runCreate`, package doc) and `cli_test.go` row trace to G8.

**Findings**

1. Severity MEDIUM, class `scope`, location `docs/overview.md:768-771`. The diff adds overview lines for the network page and the tented refusals, which the entry excludes ("Takes: D1 whole but the overview rows"), so it does work that belongs to another part. Evidence: decision record line 5, and diff piece `002-docs.diff` lines 23-26. Fix: drop the four added lines and leave the overview rows to the part that takes them, or have the parent rule that this part may carry them.

No goal point is left unbuilt.

Tool calls: none.
