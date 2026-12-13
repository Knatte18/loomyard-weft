# Hold the autorun files read-only in the agent policy once tenter has them

`autorun-files-read-only-policy` · Note · enhancement

Depends on: [`agents-never-write-autorun-files`](design-agents-never-write-autorun-files.md)

## Seen

`internal/autorunfiles` lists the files an editor or direnv runs on open: `.vscode/tasks.json`, `.vscode/settings.json`, `.envrc` and `.idea/`.
Finalize halts a change that adds or changes one until the operator runs `lym loom autorun-approve` from a host shell (agents-never-write-autorun-files).
A tented session can still write them in its worktree, where they run when the operator opens or enters the worktree before any landing.

lym's shipped policy `internal/tenting/agentpolicy/grants.yaml` must parse to the same policy as tenter's `cli/testdata/lym-agent/grants.yaml` at the tenter version go.mod requires (`TestAgentPolicy_MatchesTenterLymAgentTestData`), so lym cannot add read_only entries alone.

## Idea

Once tenter's lym-agent test data holds the same entries, bump the tenter requirement in go.mod and add to `grants.yaml`'s `read_only`, one entry per `internal/autorunfiles` pattern under `${worktree}`, each with `missing: forbid`:
a path absent at the start is kept from appearing, and a present one is mounted read-only.
`.vscode/tasks.json` under forbid with no `.vscode` at the start keeps `.vscode` itself from appearing, which suits a worktree too.
A test can then hold `read_only` to cover every pattern, so a new list entry fails until the policy covers it.

Waits on: tenter's lym-agent test data change, which the parent asks the tenter hub's orch for; that is no entry of this board.

No start guard is added here: under the shipped policy a guard refusing a start whose tent can write these paths would stop every tented start until the entries land (decision of agents-never-write-autorun-files, 2026-12-13).
