---
dispositions:
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed-differently
    reason: "The proposed check reads the raw value for an `${env:` marker, but `replaceSequence` and `openMapEntryNode` in `internal/yamlengine/set.go` decode a list or mapping value as YAML, so `[\"\\x24{env:NAME}\"]` passes it and is stored as a live marker; D4 also refuses a marker in any scalar the value decodes to. The refusal alone left the leak open through a config layer D4 never judges: a sandbox task's agent writes `drift.diff: ${env:NAME}` in its own worktree, and `drift status` prints the expanded value in its refusal (`LoadConfig` in `internal/driftengine/config.go`). D7 now gives the child a fixed list of variables instead of the daemon's environment."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
---

# Round 2 fixer-report: discussion decision record

## Changes

All changes are in `_lym/discussion/decision-record.md`.

- F10: D6 puts both roots at the recorded anchor in the records worktree, opens an `os.Root` there first, refuses a symbolic link on the way, and opens `_lym/`, `.lym/logs/`, `.lym/loom/` and `.lym/shed/` through `Root.OpenRoot`.
  The link check also covers the anchor's components, which a sandbox agent can write too.
  D6's Bound states what a swap after the check can reach; the tier 2 smoke criterion gains the replaced `_lym` and the `.lym/logs/` link to `../reed.json`.
- F11: D4's category bullets become one rule that admits a `CategoryNone` key alone, with Confinement judged by its own bullet; the Rationale, the Bound and the tier 0 criterion follow the proposal.
  The unverified fact was read in the code: no `CategoryNone` key of claude, codex, darn, harden or logger is a command lym runs, and view's key is Cross-pair.
  `hardener.harness` names a command, but lym only prints it into the campaign's seed brief (`internal/hardenshed/substrate.go`).
  Added beyond the proposal: D4 refuses `codex.home` and `codex.operator_home`, both `CategoryNone`, since `prepareHome` in `internal/shuttleengine/codexengine/home.go` writes and links files under the directory the first names, outside every tent.
- F12 (fixed differently, see frontmatter): D4 gains the marker bullet and its reason, D7 the fixed environment, and the tier 0 criterion a marker row in both spellings and a child-environment row.
  The plan writer's notes say what the fixed environment means for the smoke test's git setup.
- F13: D2's Bound says which rows pass a positional, and that the slug of `loom status`, `drift status` and `loom resume` never enters the argv; the tier 0 criterion gains the `loom resume` argv.
  It also names a `config` row's module as that row's payload, since `lym config` takes it as a positional.
- F14: `board queue` is dropped from D3's Writes, and D3's Bound says the release queue's order stays with the sandbox's orch or the operator.

No test was added or changed, so nothing was red-checked; the round's target is a decision record.

## Self-check

- fix-proposal, BLOCKING, the marker refusal leaves the same leak open through `drift status`: fixed, D7 passes a fixed list of variables to every child.
- fix-proposal and fix-way-forward, MEDIUM, an absent directory under D6's roots fails the whole read: fixed, the listing skips it and a path under it fails as not found.
- fix-way-forward, MEDIUM, the way forward for a key no entry covers is a dead end: fixed, the refusal names the moved key's new path or the `--resolved` read, which lists every template key where the proposed `--print` may not.
- fix-claims, MEDIUM, lym writes nothing in `codex.operator_home`: fixed, D4 says the links point into it.
- fix-claims, LOW, a key added under a `CategoryNone` block is admitted: fixed, D4's Bound says so.
- fix-claims, LOW, a marker also reads the sandbox's `.env` file: fixed, D4's Rationale names it.
- fix-consistency, LOW, the refusal sentence leaves out the module and Codex bullets: fixed, it names the module or key and the rule that refused it.
- fix-consistency, LOW, the Confinement bullet states an admission in a list of refusals: fixed, it is a refusal again.
- fix-consistency, LOW, the release-queue exclusion sits outside D3's Bound, which Scope's Out line points at: fixed, moved there.
- fix-way-forward, LOW, the symbolic link refusal names no way forward: fixed, it names the component and who restores it.
- fix-consistency, LOW, the support log's Q7 still names the code worktree's `.lym/`: disputed, premise false; the ledger records what the interview picked, and the fork says a record of the interview needs no change.

The D7 change was made after the forks returned, so no fork has checked it.

## Disputed

None of the review's findings.

## Deferred

None.

## Rulings

None.
