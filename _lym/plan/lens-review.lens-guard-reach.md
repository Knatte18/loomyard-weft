```yaml
lens: guard-reach
outcome: reported
```

I traced every guard, refusal and branch the cards add. Most can be reached from a real entry point and are guarded wherever their site recurs; the defects are listed below, and none is blocking.

**Guards that can be reached, with no unguarded recurrence:**
- **Card 1:** the `parseTent` refusals, reached through `langtable.Parse`.
- **Card 2:** the D13 old-policy refusal in `forAgent`, which every caller of `tentConfinement` reaches, and nested starts read the same copy.
- **Card 3:**
  - `markOperatorStep` at the three resolution sites. `hubgeom` and `gatecli` reach it through `CodeRunConfinement`.
  - The `refusedStart` branch for tenter's line of a layer enforced at approval and missing now. `tenting.MissingLayer`'s other caller, `internal/tenting/hostgit.go:158`, keeps its own path.
  - The `required: true` branch, reached when a copy was approved on a machine that already lacked the layer. tenter v0.15.0 `cli/command.go:573` prints `...a layer is missing: %s; way forward:...`, so the `[^;]*` capture fits.
- **Card 4:**
  - The `~/` host-path branch.
  - The check on a link at a `{agent_cache}` setting's value, which a session can plant by replacing `go-build` inside its own hub's cache.
  - The `TentNames` drop, which covers every `LineWithEnv` caller. The one `Argv` caller that passes an env, `internal/claudecli/machine.go:388`, holds only `CLAUDE_CONFIG_DIR` and the account's variables, so no tent-set name collides there.
- **Card 6:** the npmrc refusal. tenter's `exec` access includes read (`docs/grants-file.md:55` at v0.15.0), so the probe sees the file.
- **Card 7:** the Codex root branch, through `Spec.Confined` and `OpenSpec.Confined`.

**Findings:**

1. LOW, card 2 (D4), the link refusal's stated input cannot occur.
   - The card says a session can replace the per-hub directory with a link, since the grant on `${agent_cache}` lets it write that directory's entries.
   - A session cannot do that. The `agent-cache` grant's path is the per-hub directory itself, which tenter binds into the private home, a per-start tmpfs (policy header and the `private:` section). The session can neither rename that mountpoint nor write its host parent, `~/.cache/lym-agent`.
   - So the row `AnAgentCacheThatIsALinkIsRefused` reaches only a link a host process made.
   - The link a session can plant is one at a tent setting's subdirectory, such as `{agent_cache}/go-build`, which card 4's check guards.
   - Fix: name both real inputs in the Intent, a host-made link at the per-hub directory and a session-made link at a setting's subdirectory.

2. LOW, cards 3 and 4 (D4, D13), the operator mark on card 4's link refusal is unstated.
   - Card 3's `markOperatorStep` marks only an error that matches `tenting.ErrNeedsOperator`. Its Intent lists only card 2's two refusals as inputs.
   - Card 4's `tentSettings` returns `ensureBeneath`'s refusal for a link at a setting's value, but says nothing about keeping the sentinel.
   - If that wrap drops `%w`, the refusal D4 names, which "carries the operator-approval mark", reaches no mark, and the run does not halt for the operator.
   - Fix: card 4 states that `tentSettings` wraps `ensureBeneath`'s error with `%w`, so it still matches `ErrNeedsOperator`.

3. LOW, card 5 (D6), one PATH source stays unresolved.
   - The operator's own tented launch builds its line through `Confinement.Argv` at `internal/claudecli/machine.go:388`, so its session gets the PATH tenter's `env.keep` passes, not a resolved one.
   - fnm's Node, reached only through a link under `/run`, stays unreachable in that session.
   - The record names only `codeRunPath` and the pane line, so this may lie outside scope. If so, card 5's Intent should say that the operator launch keeps the unresolved PATH.

Tool calls beyond my context:
- `git show v0.15.0:cli/command.go` in tenter: the exact text of the `required: true` refusal line, to check the capture.
- A grep for `MissingLayer(` and `.Argv(` callers: whether the guarded sites recur outside the cards.
- `internal/claudecli/machine.go:350-392`: what env the operator launch's `Argv` call passes.
- A grep for what fills the operator launch's `Env`: whether it can hold a name a tent setting sets.
- `docs/grants-file.md` at tenter v0.15.0: whether `exec` access includes read, which decides whether the npmrc probe can see the file.
