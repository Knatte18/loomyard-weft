```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code paths that meet each decision's changes to see whether each change holds against code that already runs.

**Findings**

1. **MEDIUM. Constraints (`PATTERN-file-length`), D2 and D3: the file-length ratchet must be edited in the same change, and the record doesn't say so.**
   - The record says `finalize.go`, `destroy.go` and `pushclassified.go` "may only shrink" and treats that as the whole rule.
   - `fileLengthFailures` in `cmd/lym/filelength_test.go` also fails a listed file that shrinks without its entry being lowered. The failure text is "under its ratchet entry of %d; lower the entry to %d". A file that drops to 1000 lines or fewer fails with "remove its ratchet entry".
   - D2 moves Finalize's choices out of `internal/landingshed/finalize.go`, so that file will shrink and its entry (1547) must drop. The same applies to `destroy.go` and `pushclassified.go` if D3's engine moves touch them.
   - Peers `test-cut-shuttle` and `test-cut-webster` both list `cmd/lym/filelength_test.go` in their changed paths, so this edit will meet theirs at merge.
   - Fix: the Constraint names the entry update, and Open risks names the shared ratchet file.

2. **LOW. Scope, D2: `docs/overview.md`'s module tree has no row for `internal/landingcore`.**
   - The tree lists `fabriccore`, `loomcore` and `gatecore`, each described as decisions from plain facts tested at tier0.
   - The `landingshed` row, and the line saying `landingshed` consumes it, describe Finalize as the place that decides.
   - No mechanical guard checks this tree. `TestOverview_RealFilePassesCheck` checks `PATTERN.md`'s overview, not this doc. So the stale row will survive every gate.
   - The webster peer edited `docs/overview.md` for its own core.
   - Fix: add the overview row, and the edit to the `landingshed` row, to Scope.

3. **LOW. D2 and D4: the shared kit `envkit.LandingDeps` builds a `landingshed.Deps` "with every field the landing constructors require".**
   - `loomcli`'s `rownotice_test.go` uses it.
   - D2 says Finalize keeps its reads, so `Deps` seams should survive. But D4 deletes the stand-ins behind some seams, and a rule move may drop or reshape a `Deps` field.
   - Scope doesn't say that `internal/testkit/envkit` changes with `landingshed`'s exported `Deps`. The webster record stated the same for its kits.
   - Fix: a Constraint that `envkit.LandingDeps` keeps building, or changes along with any `Deps` field that changes.

4. **LOW. D2: one line of `pattern/PATTERN-loom-core.md` reads differently after the move.**
   - The line is "A rule a landing or push engine owns, such as `internal/landingshed`'s … is tested in that package."
   - Once landing rules live in `internal/landingcore`, the line still points `loomcli` test deletions at `landingshed`.
   - It stays true if `landingcore` is read as part of landing, so this is a wording drift, not a break. The Notes could mention it.

**Paths traced**

- **D2, leaf import check:** `internal/fabriccore/leaf_enforcement_test.go` is per-package and has no central registry in `cmd/lym`. D10's "leaf import test like `fabriccore`'s" is self-contained. Survives.
- **D2, PR resolver:** `ResolvePullRequest` stays, as `PATTERN-landing` requires. Survives.
- **D2 and D3, file-length ratchet:** `cmd/lym/filelength_test.go` breaks unless the entries are updated (finding 1).
- **D2, overview module tree:** `docs/overview.md` goes stale (finding 2).
- **D2 and D4, kit:** `envkit.LandingDeps` is at risk (finding 3).
- **D3, `fabriccli` and `gitrepo` external rigs:** `hubforge` imports both packages. D3's rows over unexported functions must be internal tier0 tests, and D5 puts only the rig and flows outside. Survives.
- **D3, `gitrepo` classifiers:** these parse git stderr inside `gitrepo`, which `PATTERN-gitrepo-client-boundary` allows. Survives.
- **D7, builder caps:** `scankit.RequireFixtureBuilderCap` counts `hubforge` and `gitkit` calls only, consistent with excluding `gitrepo`. For `fabricengine`, lowering an existing constant survives.
- **D7, guard tests:** `teardown_enforcement_test.go` and the `remoterefslock` scan are kept. Survives.
- **D8, test-count gate:** the count baseline is the merge base's. A new package `landingcore` has none. Cutting lowers counts, and new rig, flow and cap tests are offset by deletions. Survives, and D8 already covers a raise.
- **D9:** writes only `.scratch`, with no committed report. Survives.
- **D11:** the edits to `loom-landing.md` sections sit beside `test-cut-loom-plan`'s `loomcli` edits, which Open risks already names. Survives.
- **D10:** `PATTERN.md` is unchanged, so no headroom path applies. Survives.

**Tool calls**
- Searched `cmd/lym` and `internal/*core` for a leaf-package registry, to see whether a new leaf must be registered centrally. My context lacked it.
- Read `docs/overview.md`'s module-tree lines and searched for a guard over them. My context lacked the doc.
- Read the shrink rule and messages in `cmd/lym/filelength_test.go`, plus `internal/testkit` uses of `landingshed`. My context had the ratchet numbers but not the shrink rule, and not the kit.
- Searched for `TestOverview_RealFilePassesCheck` to find what the overview guard checks. Unknown from context.
- Read `internal/pattern/overview_test.go` and the overview functions, which confirmed the guard checks `PATTERN.md`, not `docs/overview.md`.
