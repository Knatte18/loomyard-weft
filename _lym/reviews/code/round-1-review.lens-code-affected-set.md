```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change: the affected set I found, and whether the diff covers it**

1. **`shellguard.Rows` gains a `StrayLymDirs` argument.**
   - Production callers: `shellguard` init, claudeengine `standingDeniesFor`, `shellGuardDenies`, `guardCandidates` and its own init, and codexengine `installedGuards` and `guardCandidates`. All are updated.
   - Test callers: `cmd/lym/norecoverydeny_test.go`, orchcli `denypython_integration_test.go`, claudeengine and codexengine tests, `shuttleparity/seats_test.go` and shellguard tests. All are updated.
   - No doc quotes the old signature. Covered.
2. **New `lym-dir-outside-anchor` row.**
   - `internal/shellguard/doc.go` is updated.
   - claudeengine `doc.go` is updated (the `standingDeniesFor` sentence plus a new sentence).
   - The Claude deny notice, settings and manifest, and the Codex guards and manifest all carry the stray value. Covered.
   - Not covered: `docs/overview.md:977` lists which Codex rows are conditional and on what. It names the python, publish and refuse-raw rows, but not the new row or its condition.
3. **`shuttleengine.Config.StrayLymDirs`, filled by `withStrayLymDirs` in `NewRunner`.**
   - Through `NewRunner`, every hub runner picks it up: orchcli, pairteardown, loomcli, creelcli, tendercli, battencli, shuttleengines `Access` (in-process and brokered), and tmuxrec.
   - `NewDetachedRunner` (standalone burler and webster) does not, which matches PATTERN-cwd-resolution's Detached runners section.
   - Seam markers are added in five wiring test files. `internal/loomcli/wiring_darn_test.go` has a second `shuttleengine#Config` marker block at line 546 without the new marker. Whether that block needs it is the reflective wiring test's call, which is the gate's to decide; I raise no finding.
   - `internal/shuttleengine/doc.go:41` describes `NewRunner` and is still accurate. Covered.
4. **Finalize's `changeStop` and `strayLymStop`.**
   - `landingshed/doc.go` and the `finalize.go` Call doc are updated.
   - `seam_enforcement_test.go` adds the `lymdirs` import to the allowlist.
   - The halt carries a `way forward:` clause (PATTERN-refusal-way-forward), and `git rm` is not a denied form. Covered.
   - Not covered: `docs/overview.md:1875-1876` describes what Finalize halts on after each parent merge. It names only the autorun halt, not the new halt.
5. **Repository rules.**
   - PATTERN-shell-guard-table: every engine renders the new row. Covered.
   - PATTERN-lym-files: directory names come from `lymdirs` constants in both production files. Covered.
   - PATTERN-code-conventions: no `doc.go` holds another package's rule. Covered.
   - PATTERN-engine-parity: both engines list the row under the same key. Covered.
   - Declared PATTERN changes: the directive declares none, so there is nothing to check.
   - Stencil wording: the diff changes no stencil.
6. **Commit messages.**
   - Both feature commits carry `Root-Cause:`, and no `Pattern-Departure:` or `Loosened-Check:` trailer is needed.
   - Commit 9a4761f says the check halts on "a path the task head holds". The code halts on a changed path that still exists in the worktree (`os.Lstat`). The change description states that correctly; the commit message is only imprecise, and I raise no finding on it.

**Findings**

- **LOW · consistency · `docs/overview.md:1875`.** The overview's Finalize passage lists the autorun halt after each parent merge but not the new halt on `_lym` or `.lym` paths at a worktree root that is not the anchor. Evidence: `docs/overview.md:1875-1876` against `internal/landingshed/finalize.go:381,688` (`changeStop`). Fix: add one sentence naming the new halt and its way forward.
- **LOW · consistency · `docs/overview.md:977`.** The overview's Codex passage lists which shell guard rows are conditional and on what, but not the new `lym-dir-outside-anchor` row, which a hub runner adds when the anchor differs from the worktree root. Evidence: `docs/overview.md:977` against `internal/shuttleengine/codexengine/guards.go:87` and `internal/shuttleengine/config.go` (`withStrayLymDirs`). Fix: extend that list with the new row and its condition.

**Tool calls**

1. A grep for the changed functions' other callers and for docs listing rows or the autorun halt. The context held only the diff's own call sites.
2. Reads of the matching lines in `docs/overview.md` and the engine docs. The manifest had not read `docs/overview.md`.
3. `docs/overview.md:1870-1880` and `970-980`, plus a grep for rules naming `overview.md`, to confirm the stale passages.
4. A per-file count of seam markers. The manifest held only the diff's marker hunks.
5. The second seam block in `wiring_darn_test.go`, to see its context.

I created no throwaway repositories.
