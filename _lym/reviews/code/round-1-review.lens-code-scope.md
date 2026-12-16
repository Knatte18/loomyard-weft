```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the issue imported under `## Goal`.

**Decisions** (the record has no `## Decisions` headings and no `Added after Discussion` entries, so these are the Goal points):
- G1: `PATTERN.md` and `pattern/` lie at the anchor, and lym reads them there.
- G2: a repository that keeps them at the root keeps working; lym reads the anchor first, then the root.
- G3: lym never creates a file of its own outside the anchor.
- G4: sweep every other path lym reads or writes at the worktree root and move it to the anchor, with the root as fallback.

**Per change → decision**
- C1 `internal/pattern`: `ReadOverview`, `TreeDirs`, `InTree`, `Directive(anchorPath, worktreeRoot, …)`, `readOverviewIn` → G1, G2.
- C2 `internal/patternlint`: `Lint`, `BaseAt`, `mergedBytes` and `readOverview` take the anchor, and commit reads walk `TreeDirs` → G1, G2.
- C3 every directive caller passes the anchor → G1, forced by C1's signature. The callers are burler, darn, gatefixer, loomengine tables, operatoragent, sampler, the bouncer, weaver, webster render/merriam/verifyfixer, the loomcli and gatecli fixer wiring, and shuttlecli and shuttleparity.
- C4 the anchor threaded to the lints → G1, forced by C2. This covers `loomshed.PatternBaseReader`, `NewVerifyGate`, the `PlanContext.AnchorPath` field and `patternPlanFindings`, plus the shedrecipe callers, gatecli `runLints`/`runKeyLints` and loomcli `lintpattern`/`validate`.
- C5 loomcli `raddlecontext` reads through `pattern.ReadOverview` → G1 (a reader of PATTERN).
- C6 landingshed merge overlap: `computeOverlap` with `patternDirs`, `Deps.AnchorPath`, and the import allowlist entry → G1 (this reader of PATTERN changes from commits).
- C7 harden sandbox: `SandboxRoot` takes the anchor; the harden verbs, `HardenReapDeps`, pair teardown's clear at the anchor and the roleguard walk-up all follow → G3, G4.
- C8 the split of `sandboxclear.go` out of `teardown.go`, plus the `judgeParentMerge` `newTip` cut and the merged comments in `landingdeps.go`, `wiring.go` and `bouncer.go` → forced by `PATTERN-file-length`. Commit f33ff2d cuts files the ratchet lists: `landingdeps.go`, `wiring.go` and `finalize.go` are ratcheted (1254, 1661 and 1615 lines), and `teardown.go` is at 968 lines.
- C9 the stencil banners, the judge and fixer stencil wording, the `pattern` and `patternlint` doc.go files, `docs/overview.md`, the `pattern/PATTERN-lym-files.md` bullet, and the geometry and field doc comments in burlerengine, hubgeom, shedadapters, weaver, webster and samplerengine → forced docs for C1 and C7.
- C10 test updates and new test rows (pattern, loomshed, landingshed, websterengine, samplerengine, loomengine `plan_test`, fabriccli roleguard, hardencli, gatecli, verifygate tests) → forced by C1, C2, C6 and C7.

**Per decision → changes**
- G1: C1–C6, C9, C10.
- G2: C1, C2; the fallback rows are in `TestReadOverview` and `TestPatternBaseReader`.
- G3: C7 (the sandbox root was the one place lym created a file outside the anchor). `hardencli`'s `.dev-bin` stays at the root; the summary justifies it as the repository's own dev build.
- G4: C7, plus the summary's list of paths the sweep checked and left alone. The sandbox gets no root fallback. The summary's "Design decisions" explains why, and I accept it. The goal's fallback is "until the repository has moved", which fits repository files, not lym's own cache. A subfolder-anchored hub could not clear a sandbox at the root before this change anyway, and a root-anchored hub, where anchor and root are the same, sees no change.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point has changes that build it.

Tool calls:
1. Checked `cmd/lym/filelength_test.go`'s ratchet membership, the stat of commit f33ff2d, and the line counts of the four files it cut. My context did not show whether the length-cut hunks were forced by the ratchet.

I created no throwaway repositories.
