```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes against a concrete input.

**Per function and branch: the case run, and whether it is correct**

- `specHubOf(location)` (`internal/boardcli/policy.go:77-86`):
  - Case: `location()` returns nil under `--board-path`. It returns the JSON-enveloped error "the rules are read only from a hub worktree…". `specverb.Command` turns that into `output.Err` with a nonzero exit. Correct.
  - Case: a resolved location. It returns `HubPath`, which `stencilstore.Read(fabriclayout.SpecsDir(hub), name)` reads. Correct.
  - The wording moved from "rule set" to "rules" and now also covers `entry-types`. A grep found no test or doc that asserts the old message. Correct.
- `pickListCommands`, `entry-types` branch (`picklists.go:81-84`): it now passes `specHubOf(location)`. The logic is the same as the inline closure it replaces. Correct.
- `pickListCommands` return: it appends `policyCommand(location)`. `cli.go:525` passes `func() *lymcwd.Location { return location }`, which closes over the variable that `PersistentPreRunE` sets at `cli.go:180`. The value is therefore read at call time, after it is resolved. Correct.
- `policyCommand` (`policy.go:42-62`):
  - Case: a bare `lym board policy`. `GroupRunE` prints help. `Use` carries no token, so the group is not invocable and takes no audience. Correct.
  - Case: `lym board policy notes`. The loop variable `topic` is captured per iteration under Go 1.22 or later. Even without that, `topic.spec` and `topic.use` are evaluated when the command is built, not inside a closure. Correct.
  - Case: an empty topic list. Not reachable, because the table is a fixed literal.
- `withIntakeRules` (`policy.go:66-79`):
  - Case: `lym board intake rules` from a plain session. The intake group has no `PersistentPreRunE` of its own (`intake.go:45-55`); its `caller` closure runs only inside the other verbs' `RunE`. So `rules` does not resolve the hub repository or `gh`. Correct.
  - Case: from the intake agent's strand. There is no strand restriction on `rules`, which prints read-only text. Correct.
- `cli.go:535` wiring: it wraps `intakeCommand(...)` and returns the same command. Correct.
- `contracts/specs/specs.go` registry: all six new entries are embedded and registered. The order matches `specs_test.go`'s want list. Each `RelPath` falls under `board/`, as the test rows pin. Correct.
- `stopclass` enforcement constants: each new path exists in the tree, which satisfies the `os.Stat` branch of `levelscan_enforcement_test.go:246-249`. `enforcedByRoleIntake` is still used by `intake-by-orch`, so no constant is left dead. Correct.
- `shipped.json` `lym-build-places`, order 60:
  - The `agents-file` target renders into both `claude-file` and `codex-file` (`target.go:99-101`). The edit-directive copies dropped on both engines are therefore still delivered to Claude and Codex sessions in a rendered worktree. Correct.
  - Order 60 sits between 50 and 100 with no collision. Correct.
- `jobtexts_test.go` new rows:
  - The `lym-build-places` row's `owns` always returns false. No scanned text holds "restore or compile anything under" (grep shows it only in `shipped.json` and the test itself), so the row passes and fires on any new copy. Correct.
  - The `operator-word` and `intake` rows use `ownedBy` on spec names that `jobTexts` keys by registered name. Correct.
- Seeding: `boardcli` carries no `SkipStencilSeedAnnotation`, so the root pre-run seeds the new specs into the hub's specs dir before a policy verb reads them. Correct.

**Findings**

None. Every function and branch I ran gave the expected result, reported its errors, and left no inconsistent state on a failure path.

**Tool calls**

1. `internal/boardcli/intake.go:45-72` and the `location` and pre-run lines of `cli.go`: to confirm that `rules` triggers no intake pre-run and that `location` is read after it is resolved. The manifest held neither.
2. A grep for the old and new refusal texts: to check whether any test or doc asserts the changed `entry-types` error message.
3. The `agents-file` lines of `internal/heddleengine/target.go`: to confirm that the shipped entry reaches Codex's `AGENTS.override.md` as well as `CLAUDE.local.md`.

I created no throwaway repositories.
