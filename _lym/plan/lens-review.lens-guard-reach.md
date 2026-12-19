```yaml
lens: guard-reach
outcome: reported
```

Lens guard-reach: I traced each guard, refusal and branch the cards add back to a real entry point.

**Findings**

1. **BLOCKING** — Card 12 (planglyph-two-flows), the hostile-git test.
   - The card says `TestHostileGit_RunsNoPlantedCodeAndIsNoQuarryOutage` calls `t.Parallel()`, "since the stand-in shapes set `PATTERN` only for the exec they start". That is false.
   - Each stand-in shape sets the whole process's `PATH` with `t.Setenv("PATH", bin)` (`internal/planglyph/delta_integration_test.go:126`). Its doc comment says "It is serial: it replaces PATH" (`:75`).
   - `Delta` and `EncloseAt` reach git through `quarryGit.run`, then `gitexec.Run(args, root)` (`internal/planglyph/repo.go:76-77`). That path has no seam for a per-exec PATH.
   - The stand-in-git branch, "git gone" or "git killed" giving no `ErrQuarryUnavailable", can therefore only be reached with the process PATH replaced. `t.Setenv` panics in a test that has called `t.Parallel`, so the test fails before it reaches the branch.
   - Fix: keep the test serial, with no `t.Parallel`, and state the process-global PATH it touches. Only `TestGlyphChain_OverOneRealRepository` should call `t.Parallel`.

2. **LOW** — Card 28 (burlerengine-conclusion-rule), the fork-audit step 4.
   - The card says the caller sets `Forks` and `Warnings` "only when the conclusion says the audit ran". Today's `concludeFix` also sets them when the audit returns a violation: `base.Forks, base.Warnings = forks, warnings` runs before the `if err != nil` return (`internal/burlerengine/fix.go`, the `auditFixRound` block).
   - On a violation, `auditFixRound` returns nil warnings and `len(selfCheck.Forks)` forks (`internal/burlerengine/cluster.go`, the violation return). So the "violation with a failed gate" row must also mark the audit as ran and carry the fork count, or the fix result's `Forks` field changes.
   - The card's row list marks the audit as ran only for the warning row. It should say the violation row carries the audit too.

**Out of my lens**
- Card 7's heal step calls `fabricengine.WriteOrigin(rec *Mutations, …)` from a loomcli test. The card does not say where the test gets a `*fabricengine.Mutations`. Row-validity should check whether a test can build one.

**Tool calls**
- I read `internal/loomcli/sharedbootstrap.go:110-200` to confirm that the first-seed pin guard and the origin commit run on every call. My context held only the line numbers.
- I grepped the `openRepoWithGit` and `git.failure` sites in planglyph, to check whether the precedence recurs at any site card 11 leaves out.
- I read `internal/planglyph/delta_integration_test.go:72-137` to see how the stand-in git sets PATH. My context held only its summary.
