```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. I traced what the diff's changes force outside the lines they touch.

**Affected sets, per change**

1. `shellguard.Rows` takes a third argument, `StrayLymDirs`.
   - Production callers: claudeengine `settings.go` (`shellGuardDenies`, `init`) and `manifest.go`, codexengine `guards.go` and `manifest.go`, and `shellguard`'s own `init`. All covered.
   - Test callers: `cmd/lym`, `orchcli`, both engines, `shuttleparity`, `shellguard`. All covered.
2. `standingDeniesFor`, `shellGuardDenies` and `guardCandidates` signatures. All callers updated. The claudeengine `doc.go` is updated.
3. `shellguard` imports `internal/lymdirs`.
   - The test allowlist and the package doc are updated.
   - `pattern/PATTERN-leaf-packages.md` is **not covered** (A1).
4. `shuttleengine.Config.StrayLymDirs`, filled only in `NewRunner`.
   - `NewBrokeredRunner` goes through `NewRunner`, so it is covered.
   - Launch and relaunch both call `Prepare` with the runner's `cfg`, so they are covered.
   - `NewDetachedRunner` has its anchor outside the root and is deliberately left out.
   - `lym shuttle manifest` calls `Prepare` with no Runner and is **not covered** (A2).
   - The `//lym:seam` marker lists in battencli, loomcli and envkit are covered.
5. New row `lym-dir-outside-anchor`: installed hook, notice and manifest.
   - Codex's overview sentence is **not covered** (A4).
   - The overview's Claude list already omits older rows such as amend and tmux, so I raise nothing new there.
   - The row sets no `Forms`, so the no-denied-recovery scan is unaffected.
   - The parity fixture and engine tests never build the row (A5).
   - The load-time text check never sees the row (A6).
6. Finalize's new halt (`changeStop`, `strayLymStop`).
   - The `landingshed` `doc.go`, the `Call` comment and the import allowlist are covered.
   - The `docs/overview.md` Finalize passage is **not covered** (A3).
   - `PATTERN-landing` states nothing the halt contradicts.
   - `autorun-approve` shares no changed code.
7. Stencils: none changed. Declared PATTERN changes: none declared.
8. Commits: there is no `Pattern-Departure:` trailer, so nothing excuses A1. Both `Root-Cause:` trailers match the code.

**Findings**

**A1 — BLOCKING, consistency — `pattern/PATTERN-leaf-packages.md:72`**
- Summary: `shellguard` now imports `internal/lymdirs`, but the closed import set in the leaf-packages rule still reads "Imports only the standard library, `internal/agentname`, `internal/gateslot` and `internal/langtable`."
- The diff widened the test's `allowedImports` and not the rule it enforces. `PATTERN-leaf-packages` allows only the closed set.
- Evidence: `internal/shellguard/straylymdirs.go:12`, `internal/shellguard/rows_test.go:22`, `pattern/PATTERN-leaf-packages.md:72-77`.
- Fix: add `internal/lymdirs` to that sentence, plus a bullet saying it is admitted for the names of lym's directories, which the lym directory row refuses a shell write into.

**A2 — MEDIUM, scope — `internal/shuttlecli/manifest.go:117` (`manifestReportOf`)**
- Summary: in a hub whose anchor is a subdirectory, `lym shuttle manifest <seat>` omits the new guard that a real launch installs.
- The verb loads its config with `shuttleengine.LoadConfig` and passes it through `shuttleparity.Report` to `PrepareEach` and `engine.Prepare`. No Runner is built, so `StrayLymDirs` stays zero.
- The verb's help promises one item per guard the session is given. The refuse-raw row does appear, because each engine loads that list itself.
- Evidence: `internal/shuttlecli/cli.go:120`, `internal/shuttlecli/manifest.go:117-147`, `internal/shuttleparity/report.go:60`, `internal/shuttleparity/prepare.go:106`, `internal/shuttleengine/run.go:168`.
- Fix: export the `Config` method as `WithStrayLymDirs`, and have `manifestReportOf` apply it with `layout.AnchorPath()` and `layout.WorktreePath()` before it calls `shuttleparity.Report`.

**A3 — LOW, consistency — `docs/overview.md:1875`**
- Summary: the overview's Finalize passage describes the autorun halt after each parent merge, but not the new halt that runs just before it at the same two places.
- Evidence: `docs/overview.md:1875-1876`, `internal/landingshed/finalize.go:381` and `:688`.
- Fix: add a sentence saying that after each merge of the parent it first halts a change that adds or changes a path under `_lym` or `.lym` at a worktree root that is not the anchor, until the path is removed from the task branch.

**A4 — LOW, consistency — `docs/overview.md:977`**
- Summary: the Codex sentence spells out when the conditional shell guard rows are installed (python, publish, refuse-raw) and omits the new conditional row.
- Evidence: `docs/overview.md:977`, `internal/shuttleengine/codexengine/guards.go:87`.
- Fix: after the refuse-raw clause, add that the lym directory row follows a worktree root that is not the anchor.

**A5 — MEDIUM, scope — `internal/shuttleparity/seats_test.go:58`**
- Summary: no test builds a shuttle `Config` with a non-zero `StrayLymDirs`, so dropping the row from `NewRunner`, from either engine's hooks or from either manifest would break no test.
- Every engine and parity test passes the zero value. Only `shellguard`'s own tests render the row. The parity test pins the refuse-raw row this way through its fixture.
- This guards the write that broke before.
- Evidence: my search for `StrayLymDirs` over `*_test.go` found non-zero use only in `internal/shellguard/rows_test.go:26`. See also `internal/shuttleparity/seats_test.go:58-70` and `:346`.
- Fix: set a subdirectory anchor's `StrayLymDirs` on the parity fixture's config and assert the row in both manifests, as for refuse-raw. Add an assertion to an existing `NewRunner` start test with a subdirectory anchor that the config handed to `Prepare` names the root. I did not verify which start test's fake engine records that config.

**A6 — LOW, design — `internal/shellguard/rows.go:935` (`init`)**
- Summary: the load-time check that no shipped row's text holds a quote or backslash runs on the zero `StrayLymDirs`, so it never sees the one row whose text carries run-time paths.
- A worktree path holding `'` would put that character in the steer, which the check's own comment says breaks the quoted hook command. Both engine-side checks in claudeengine's `init` use the zero value too.
- Evidence: `internal/shellguard/rows.go:906-938`, `internal/shellguard/straylymdirs.go:40-43`, `internal/shuttleengine/claudeengine/settings.go:689` and `:697`.
- I did not run a launch with such a path.
- Fix: in `strayLymDirsRow`, when a path holds a forbidden character, fall back to a steer that names the directories relative to the worktree root and the anchor without spelling the paths.

**Tool calls (4 of 6)**
1. Searched docs, `pattern/` and code for `landingshed`, `shellguard`, `Rows` and autorun mentions: the manifest held no repo-wide reader list.
2. Searched the overview for anchor and deny passages, and `PATTERN-leaf-packages.md` for `lymdirs`: only part of the overview was in context.
3. Read `internal/shuttleparity/prepare.go` and searched `shuttlecli`'s config loads: `PrepareEach` is a third `Prepare` caller, and its config source was not in context.
4. Read `internal/shuttlecli/manifest.go` and overview lines 936-948 and 977: needed to confirm A2 and A4.

I created no throwaway repository.
