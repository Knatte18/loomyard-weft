```yaml
lens: fix-claims
outcome: reported
```

Task: check the claims the fix added or rewrote against the code at HEAD (lens fix-claims).

1. **MEDIUM**: D4, the Codex bullet, "`codex.home` or `codex.operator_home`, the directories lym's untented launch preparation writes and links files in".
   - Summary: this is true of `codex.home` only. lym never writes or creates links in `codex.operator_home`; that directory is the link target.
   - Evidence: `internal/shuttleengine/codexengine/config.go:36` says "the operator's own Codex home, which lym never writes". `prepareHome` in `internal/shuttleengine/codexengine/home.go` creates `auth.json` and `sessions` in `homes.lym`, pointing at `homes.operator`. It writes the trust record and `config.toml` under `homes.lym` alone.
   - A true wording: launch preparation writes files and makes links in `codex.home`, and points those links into `codex.operator_home`.

2. **LOW**: D4 Bound, "a key added later is refused unless its module classifies it `CategoryNone`".
   - Summary: a key added later under a block already classified `CategoryNone` is admitted with no classification of its own.
   - Evidence: the rule in D4 goes by the longest covering entry. `internal/configengine/layers.go` says "an entry covers its own path and every path under it". `codex.batching_nudge`, `claude.batching_nudge` and `batcher.profiles` are such blocks.
   - A true wording adds "or it lies under an entry already classified so".

3. **LOW**: D4 Rationale, "The host expands an `${env:NAME}` marker … from the child's own environment (`internal/envsource/envsource.go`)".
   - Summary: the source is incomplete. `envsource.Build` first reads the `.env` file of the expansion directory, then lays the process environment over it.
   - Evidence: `Build` in `internal/envsource/envsource.go`, and `expansionDir` at `internal/configengine/config.go:396`, which picks the sandbox's Bolt checkout or its anchor. A marker can therefore also print a value from the sandbox's `.env`. The refusal itself still covers that case.

The other added claims hold against the code:
- **D2 and D3:** the positional and no-slug statements, and `Board.MoveInQueue`'s refusal.
- **D4:** `desktop.window_command` runs through the platform shell from untented callers. `--unset code` removes the whole mapping with `code.fixer_fan`, through `RemoveKeys`. The Cross-pair landing cap and the YAML-escape route are also as stated.
- **D6:** the `os.OpenRoot` and `os.Root` facts, the read-only grant on the hub directory, and the sandbox task's own read and write of its records worktree.

Tool calls:
- One grep/sed call, which read `RemoveKeys`, the landing cap's comment, the callers of the window hook, loom's `code` template block and the operator-home uses in `home.go`. My context showed `Unset` but not the removal itself, and only part of `home.go`.

No throwaway repository was created.
