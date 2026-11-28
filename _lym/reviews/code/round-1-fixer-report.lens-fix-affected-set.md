```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the fix's change set.

**Findings left unchecked by a search of their own:** F1, F6, F7, F11, F13, F14, F21, F22, F24, F25. I only read them against the context, and F1's dead-code guard is covered by your `cmd/lym` run.

**Findings**

- **MEDIUM. `internal/reedcli/window.go`, `handTerminalWindow`'s new `ConfigDirs(l).Board == ""` return (F9): a checkout in no hub can now run no window command at all under placement.**
  - The early return is `nil`, so `windowCmd` keeps `placing == true` and skips `placeTerminalWindow`, and no child exists to run the command either.
  - For a plain repository this differs from the no-worktree case. `placeTerminalWindow` resolves it and calls `desktophook.AfterWindow` with the standalone stack.
  - With `Board` empty that stack is the template, the worktree file and the local file (`internal/configengine/doc.go:44`). Only the local and machine layers restrict machine keys, so a repository's own `_lym/config/desktop.yaml` can name `window_command`.
  - Before this fix the child ran that command, and before the branch the verb did.
  - The new doc comment gives only "nothing is handed". The `window` help still says the placement child runs `desktop.window_command` under placement.
  - A fix that keeps F9: report "not handed" to the verb so that `placeTerminalWindow` runs, without creating anything beside the checkout.

The other sets I searched came up complete:
- **F2:** the new placement and tile keys have no literal left in `desktophook` outside the constants and struct tags. `beamsetting.WindowPlacementKey` is the beam module's own key.
- **F23:** I found no other statement outside research and benchmark docs that calls `tier3` LLM-only. `contracts/stencils/harden/harden-template-seed.md:92` counts real sessions per tier 3 test but does not say the tier is LLM-only.
- **F3:** the package-doc lines the branch added hold no other rule binding another package.
- **F8, F9 and F10 callers:** `machinecli` hands absolute hub paths to `kwinplace.Spawn`. `AfterWindow`'s callers (`ideengine/spawn.go`, `reedcli/window.go`) both get no process group.

**Tool calls** (6)
1. `git grep` for tier3 near LLM or claude: my context held only a narrower F23 search.
2. `git grep` for desktop key literals in non-test Go: F2's set beyond `config.go` was not in context.
3. `git grep` for hand-off and window-command callers: `machinecli` and `ideengine` were not in context.
4. `grep` of `configengine/layers.go` and `doc.go` for the machine category and the standalone stack: the layer rules were not in context.
5. `git diff` of added `doc.go` lines: other package docs were not in context.
6. `git grep` for tier3 near "billed" or "session": the first search did not cover that wording.
