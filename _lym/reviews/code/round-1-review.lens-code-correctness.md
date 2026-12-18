```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I traced every function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and whether it is correct**

- `sandboxhub.permits` (sandboxhub.go:51), with `orchAdmitted=true`:
  - `ly:orch`, target `lyt`, list `[lyt]`: true. Correct.
  - `ly:orch-2`: true. Correct.
  - `ly:orch-1`, `ly:orch-02`, `ly:orch-` and `ly:orchestra`: all false, because `MatchesRole` needs a canonical number of 2 or more after `orch-` (agentname.go:334-344). Correct.
  - `lyt:orch` on target `lyt`, its own hub: false. Correct.
  - `ly:orch` with target `""`: false, and no list is read. Correct.
  - A strand name that does not parse: false, nil. Correct.
  - The list read fails: the error propagates. Correct.
- `permits` with `orchAdmitted=false` (`Permits`, `RunMayWrite`): `ly:orch` gives false, and `ly:t:writer` on a listed hub gives true. Both unchanged from the base. Correct.
- `sessionAdmitted`: slug present gives true. No slug, an orch role and the flag on gives true. No slug and the flag off gives false. No slug and `planner` gives false. Correct.
- `judgeCaller` (judge.go:151):
  - Orch on `board upsert`: the caller refusal, naming "drift defer alone". Correct.
  - Orch on `drift defer`, target `other` not listed: "does not list other". Correct.
  - Orch on `drift defer` with its own hub as target: the own-hub refusal. Correct.
  - Empty target: "names no sandbox hub". Correct.
  - `SandboxesErr` set: wrapped with the read error. Correct.
- `ReadFacts` (judge.go:295):
  - Orch on `board list`: returns zero facts and reads nothing; `Judge` then refuses the caller. Correct.
  - Orch on `drift defer`: reads the list, hub, worktrees and tenting. Correct.
  - Unknown row: zero facts, and `rowOf` refuses first. Correct.
- `MayDefer` and `mayWrite` (sandboxhub.go:64-71):
  - `ly:orch` on a listed sandbox's hub path: true. Correct.
  - Unlisted hub: false, nil. Correct.
  - Unreadable Bolt shortname: the target becomes `""` and the answer is false, nil. This is the base's behaviour, unchanged.
- `OrchMaySend` and `OrchRows`: `"drift defer"` gives true, `"config"` gives false (neither of its rows is marked), and the list is `[drift defer]`. Correct.
- `HelpText`: the new line renders "… sends drift defer alone." Correct.
- `driftcli` `callerBy` with `defer`:
  - `ly:orch` in the `lyt` worktree is not on the chain and is not the parent, so it falls to `MayDefer`, which answers true and admits it. Correct.
  - `amend` from `ly:orch`: the sandbox check answers false and the caller is refused. Correct.
- The host child chain end to end: `sandboxhub.Run` sets the child's strand name to the caller (`ChildEnv`, runner.go:74). So the child's `lym drift defer` asks `MayDefer("ly:orch", sandbox)` and is admitted; the strand broker path passes `action.Starter` the same way (handlereffects.go:31). Correct.
- `strandbroker` `sandboxCallerScope` (decidesandbox.go:16):
  - Prime `ly:orch` on `drift defer`: placed in `main`, then `Judge` admits it. Correct.
  - `ly:orch-2`: the same. Correct.
  - `ly:orch` on `board list`: `RuleCaller`, before placement or any read. Correct.
  - Prime `ly:planner` on `drift defer`: placed, own slug empty, so `RuleCaller`. Correct.
  - `ly:slug:writer` in a task worktree: admitted. Correct.
  - Task orch `ly:slug:orch`: refused on `board list` and admitted on `drift defer`. Correct.
  - Worktree not found: `RuleCaller`. Correct.
  - Name does not parse: `RuleCaller`. Correct.
  - Platform or program sender: refused first. Correct.
  - An orch with `req.Sandbox == nil`: misreported, see the finding below.
- `newCallerScope`, `parseCallerName` and `placeCallerScope` refactor: the steps are identical for start, list, end, relaunch and git, and `orch` there still means the exact `orch` role. Correct.
- `Handler.Serve` (handler.go:110-116): a refused orch reads nothing of the target, and an admitted orch reads `ReadFacts` with the whole request. Correct.

**Findings**

1. **NIT, `design`** — internal/strandbroker/decidesandbox.go:25. A sandbox request with no sandbox field, sent by an orchestrator, is refused under `RuleCaller` as "an orchestrator, which drives … with drift defer alone". The real defect is a malformed request: a non-orch caller with the same request gets `decideSandbox`'s `RuleRequest` "the sandbox request carries no row" (decidesandbox.go:46-48). So the orch gets a misreported refusal. It is reachable only from a malformed wire request, since `SandboxRequestOf` always fills the field. Evidence: decidesandbox.go:25 and :46-48; handler.go:110 skips its early check when `req.Sandbox == nil`.

No other correctness finding: every other traced case gives the result the record asks for.

Tool calls:
1. Read judge.go:290-330 (the full `ReadFacts` body) and grepped `Run`'s use of the caller in runner.go; my context had only the diff hunk of `ReadFacts` and had never shown how `Run` passes the caller to the child.
2. Read `ChildEnv` in runner.go and grepped the callers of `sandboxhub.Run`, to confirm that the child `drift defer` sees the orch's strand name on both the host and broker paths.

No throwaway repositories created.
