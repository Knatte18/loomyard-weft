```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff's changes to the decisions that ask for them (lens code-scope).

**Decisions**

- G1: remove `internal/gitshim`, `internal/gitshimcli` and their commands.
- G2: remove `internal/strandbroker`, the broker files of creelcli, loomcli, webstercli and sandboxcli, and the broker use in `gatecli/farm.go`.
- G3: remove what tenting, shuttleengine, lymcwd, lymdirs and `cmd/lym` hold only for the shim or the broker.
- G4: check first for broker use without a tent or the shim, keep it, and name it in the change description.
- G5: rules. The plain branch stays, `internal/tenting` loses only what the cut leaves unused, describing tests, docs, PATTERN entries, contracts and stencils go, research docs stay, and untented protections stay.
- G6: done when the tree builds, its gates pass, and no code or current doc names the shim or the removed part.
- A1 (Added after Discussion): delete the host git code nothing in production calls and the session-start approval check. Code an untented command reaches stays, and the test-only-code guard gets no allowlist entry.

**Changes to decisions**

| # | Change | Traces to |
|---|---|---|
| 1 | gitshim and gitshimcli deleted, `main.go` wiring, `tenting/gitshim.go`, `shuttleengine/gitshimstart.go` | G1, G3 |
| 2 | `StripGitShimEnv` calls dropped in gatecli, cardverify, driftengine, languageconfig, hardencli and others | forced by 1 |
| 3 | The `shim` switch value retired in tentingstate, config, template, bar, hubview, machinesetup, beam tick, `docs/hub-view.md` | G3; docs and tests forced |
| 4 | strandbroker, creelengine broker files, creelcli dial and host files, loomcli `brokerrun.go`, webstercli `tentedrun.go`, `shuttlecli/join.go`, sandboxcli broker branch | G2 |
| 5 | `farm.go` drops the placer; farmlisten refuses every tented peer | G2; farmlisten forced |
| 6 | Tented branches and in-tent refusals dropped in reed, loom, orch, beam, batten, burler, webster, adopt, tender, pairteardown, hubgeom; `shuttleengines.Access` simplified | G2, G5 (plain branch stays) |
| 7 | fabricengine host files, `fabriccore/hostrun.go`, `ownbranch.go`, own-branch mode, `hostgitpolicy`, session-start check | A1 |
| 8 | Leaf code left unused: `fsx` below files, lock no-follow, `gitexec.Runner`, runplan no-follow lease, `ParseMergeHead`, `StdoutCut`/`StderrCut` | forced by 4 and 7 |
| 9 | `MergeTreeStages` and `InCodeStore` moved to `mergetree.go` and `codestore.go`, with tests | A1 (reached code stays) |
| 10 | PATTERN entries, overview, raddle-proposal spec, package docs, `cmd/lym` guard tables | G5, G6 |
| 11 | tmuxrec recordings re-recorded; `tenting` import allowance dropped | forced by 3 |
| 12 | agentpolicy loses `git_shim_dir`, with its comparison test | G3; carries a `Loosened-Check:` trailer |
| 13 | hardencli `TestSandboxVerbs` moved onto one worktree | none (finding 5) |

**Decisions to changes**

- G1: 1.
- G2: 4, 5, 6.
- G3: 1, 3, 12; incomplete (findings 1 and 2).
- G4: no diff hunk; `_lym/landing/summary.md` answers it, saying nothing outside a tent used either and nothing is kept.
- G5: 6, 10.
- G6: 10; incomplete (findings 3 and 4).
- A1: 7, 9. I saw no added allowlist entry in the inherited hunks.

**Findings**

1. MEDIUM, `scope`, `internal/shuttleengine/accountrelaunch.go:242`
   - Summary: `Runner.RelaunchUnderAccount` was held only for the broker and is left with no caller.
   - Evidence: its only base caller was `internal/loomcli/brokerrun.go:452`, which is deleted. At HEAD the name appears only in its definition, `internal/shuttleengine/doc.go:186` and `completionsignal_enforcement_test.go:134,171`. G3 asks for its removal.
   - Unverified: which helpers in `accountrelaunch.go` only it uses, and why the test-only-code guard passes.

2. LOW, `scope`, `internal/tenting/tenting.go:777`
   - Summary: `Confinement.StartLimit` is left unused by this cut and stays.
   - Evidence: its only base caller was `internal/fabricengine/hostgit.go:202`, which is deleted; HEAD has the definition alone. G5 asks for the deletion of what the cut leaves unused in `internal/tenting`.

3. MEDIUM, `scope`, `docs/design/gui/spec.md:85`
   - Summary: a design doc outside the exempt directories still describes the retired `shim` switch value, so G6 is unmet.
   - Evidence: lines 85-86 say "`on`, `shim` and `off` each set the hub's tenting with one click". The file is not in the diff.

4. LOW, `scope`, two leftovers that describe the removed host side, against G6:
   - `pattern/PATTERN-lym-files.md:3`: the intro still names "host stage dirs in `lym-host`", while the Temp root section below was cut to one exception, the stand-in login file.
   - `internal/fabricengine/hubpull.go:95-107`: the `runBoardPull` comment still says "A pull the host runs for a tent records nothing in env.rec". The file is not in the diff. I did not verify whether the HEAD comparison under it serves any other case.

5. LOW, `scope`, `internal/hardencli/cli_integration_test.go:37`
   - Summary: restructuring `TestSandboxVerbs` onto one worktree traces to no decision, and no traced change forces it.
   - Evidence: the only traced edit in that package is the `StripGitShimEnv` line at `internal/hardencli/cli.go:80`. The summary says "The package had outgrown its cost baseline before this change". Commit `857d3b661` carries no trailer. The summary does disclose the change, and a cost gate may have required it; I did not check that.

**Tool calls**

1. Diff file list: the inherited summary named files only in part, and grouping needs all of them.
2. Callers of `StartLimit` and `RelaunchUnderAccount` at both commits, plus the hardencli and sandboxhub hunks: the context marked the callers as not looked up.
3. The decision record: the context held only a paraphrase, and the trace needs the goal's exact points.
4. Hunks of the peripheral packages: their content was not in the inherited summary. The output was saved to a file.
5. Hunks of `looparm.go`, `gitwrap.go`, `audit.go`, `cmd/lym` and `PATTERN.md`, for the same reason. I saw only the 2KB preview, so rows 6, 8 and 10 rest on the inherited summary for those files.
6. The saved output of call 4, since its preview was cut. It ends inside `internal/shedrun/paths.go`, so I did not re-read the hunks after it.

I created no throwaway repository.
