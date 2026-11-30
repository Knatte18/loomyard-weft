```yaml
lens: fix-affected-set
outcome: reported
```

**Task:** fix-affected-set lens: check that the fix covers every member of each finding's set.

**Findings left unchecked:** none. F1, F2 and F5 were re-searched. F3 and F4 were checked from context, since their sets are one summary file and the two rename maps. F6 was not part of the fix.

**1. MEDIUM:** `_lym/landing/summary.md`, "Carrying a hub across the rename", the `flagRetiredValues` bullet.
- **Problem:** "The existing reinterpretations pass maps over the same keys they read before, so their flags are unchanged" is now false.
- **Evidence:** the F1 change to `retiredFlag` is shared, so the `beam-per-task-settings` and `beam-pull-request-modes` flags for a local-file hit now say `--layer local`. The fix updated the expected text for both (`internal/dobbyengine/reinterpret_test.go:103` and `:313`).

**2. LOW:** F1's way forward, `internal/dobbyengine/config.go:235` and `:255`.
- **Problem:** the load and lookup refusal for the same retired value still proposes `lym config beam --set <key>=…` without `--layer local`. It does so even when the file it names (`where`) is the local one, so following it writes the worktree file under a local value that still wins.
- **Evidence:** the test row at `config_test.go:62` sets `local: "pull_request: merge\n"` and expects `lym config beam --set pull_request=`. The same call covers a local-file `autonomy: unattended`. The F1 fix changed only the reconcile flag.
- **Scope:** the fix did not touch or worsen this text, so the fixer should weigh it against the rubric's scope rule.

**3. LOW:** `internal/hubreconcile/doc.go`, the new paragraph opening "Another per-machine step".
- **Problem:** it comes before the first per-machine step is introduced, so "Another" has nothing to refer back to. "Those of the step below" then points forward to it.
- **Fix:** move the paragraph after the "The beam settings the board's entries hold…" paragraph.

**Outside my lens:** on the first machine to upgrade, one walk mails a reconcile flag saying a local file's `beam.yaml` "stops loading there", then `carryAutonomyFull` rewrites that same file and mails again.

F2's other sites are covered: the "only the hub file is rewritten" comments describe their own functions and still hold. F5's two triggers keyed on the notice's value (`role-autonomy.md:5` and `orch-role.md:36`) are both updated.

**Tool calls:**
1. Grep for `retiredFlag` callers and expected `lym config beam --set` texts: the other test and source sites were not in context.
2. Grep for texts keyed on the notice's `autonomy:` value: the contracts and stencils were not all in context.
3. Grep for local-layer and once-per-machine claims: sites outside the files read were not in context.
4. Grep of `config.go` for the loader's refusal text: that file had not been read.
