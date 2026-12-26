```yaml
lens: code-affected-set
outcome: reported
```

Task: the affected set of the diff's changes (lens code-affected-set).

**List: per change, the set found**

1. **`desktoplauncher.Locate` returns `ErrDevBuild` under a dev build**
   - Callers: `claudecli/machine.go:126` and `:142`, `machinecli/cli.go:155` (used at `start.go:205`), and `dobbyengine/launcher.go:108` (used by `addLauncher` and `removeLauncherIfOwnsNothing`). Each handles any error without changing a launcher. Covered.
   - The other importers use only constants or the `Hub` type: `termwindow`, `peercli/start.go`, `cmd/lym/farmwatch.go`, `tools/machinecost`, `battencli/catchup.go`. Unaffected.
   - Tests that call `Locate`: `launcher_test.go:44` and `operator_test.go:111`. Both call it before they stamp the dev channel. Covered.
   - Tests that match `ErrNoDesktop`: `locate_test.go:58` goes through the unexported `locate`, which has no guard. Unaffected.
   - No production code matches on `ErrNoDesktop`, so the second sentinel breaks no `errors.Is` branch.

2. **New import `desktoplauncher` → `buildinfo`**
   - `buildinfo` is a leaf that imports nothing, so there is no cycle. `desktoplauncher` is not in `pattern/PATTERN-leaf-packages.md`'s closed sets.
   - The diff uses only the exported surface that file allows (`Channel`, `ChannelDev`, `IsDev`). Covered.

3. **Reworded warnings ("is kept" → "is added or removed" / "is removed") and the Debug log line**
   - A search of `internal`, `cmd`, `tools`, `contracts`, `plugins`, `docs` and `lymnet` finds no reader, assertion or doc of the old text. Covered.

4. **Envelopes of `machine start`, `register` and `unregister`**
   - Keys and shape are unchanged: `launcher` is empty and `warnings` carries the reason, as on a machine with no desktop. Covered.

5. **Behaviour: a dev build changes no launcher**
   - Docs and help the diff updates: the `doc.go` files of `desktoplauncher`, `dobbyengine`, `machinecli` and `claudecli`; the `Long` texts of the three verbs; `docs/overview.md:1551`; `docs/reference/claude-accounts.md:70`. Covered.
   - Still true unchanged: `docs/overview.md:395` and `:417`, `README.md:141`, `claude-accounts.md:80` and `:488`, and the comment at `tools/deploy/main.go:45`, which names the stamp's stencil effect only.
   - Docstrings in `internal/dobbyengine/loop.go:373` and `catchup.go:79`: **not covered**, see the finding.

6. **Rule documents, stencils and commit messages**
   - No PATTERN entry or background file describes the launchers, and no PATTERN change is declared. `PATTERN-refusal-way-forward` binds only weaver, shed and loom, and `ErrDevBuild` names a way forward anyway.
   - No stencil, spec or plugin text mentions the launchers.
   - `dobbyengine/doc.go` stands at 1000 lines, within the cap.
   - The `Root-Cause:` trailer names the defect the fix removes. No `Pattern-Departure:` or `Loosened-Check:` trailer is present, and I found no loosened assertion that needs one.

**Findings**

1. **LOW, consistency**, `internal/dobbyengine/loop.go:373`
   - Summary: two exported docstrings still state the launcher change without the dev build exception.
   - Evidence: `Run`'s doc says "Every start, a re-exec's included, adds the hub's desktop launcher when this machine owns the beam." `CatchUp`'s doc (`internal/dobbyengine/catchup.go:79`) says "Last, it removes the hub's desktop launcher when the pulled board reads that this machine owns nothing in the hub". Both are false under a dev build since `internal/desktoplauncher/locate.go:54`. The diff corrected the same statement in `launcher.go:44`, `launcher.go:79` and `doc.go:982`.
   - Fix: qualify each sentence, for example "Every start but a dev build's, a re-exec's included, adds …" and "Last, unless this is a dev build, it removes …".

**Tool calls (3)**
- Grep for launcher mentions in README, `pattern/`, `docs/`, `contracts/` and `plugins/`: my context listed only the file names of the matching documents, not the lines.
- Grep for dev build and `buildinfo` mentions in docs, rules, stencils and `tools/deploy`: the earlier search covered `docs` and the README only.
- Grep for the old and new warning texts and the envelope keys across all trees, plus the tests that import either package: the earlier search covered only `.go`, `.md` and `.sh` files for the old text.

I created no throwaway repository.
