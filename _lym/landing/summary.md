# Board policy split into topic specs; intake and build rules stated once

The `board-policy` project skill held every board rule itself, so a stencil or the orch role that needed one of those rules had no single place to read it from.
Content that more than one kind of reader needs now lives in one shipped text that each reader loads or points at.

## What changes

- **Board policy topics.**
  Each topic of the board policy is now a deployed spec under `contracts/specs`, printed by a read-only verb of the new `lym board policy` group:
  `notes`, `tasks`, `benches`, `operator-word` and `session`.
  `internal/heddleengine/board-policy.md` shrinks to the autonomy paragraph and an index of which topic to print before which step.
  The skill's description changes to match.
  Two rules go, since the board already refuses what they forbid:
  "a started run's task is frozen" (a claimed entry takes no scope edit) and "a `user` note never runs and is never promoted" (a task carrying the `user` label is refused).
- **The operator's word.**
  What counts as the operator's go-ahead, and where a decision made in chat is written down, now stand in `board-policy-operator-word-spec.md`.
  The orch role's "a question is never a go-ahead" rule and its "recorded in the same turn" opening now point at `lym board policy operator-word`.
  The role keeps only its own cases: the `parked` field, a held task and the decision note.
  The merged rule names merging and removing notes, which the role's copy left out.
- **Intake.**
  `board-intake-spec.md`, printed by the new `lym board intake rules`, holds which issues intake takes in, who runs it, and the vetting of an issue from an untrusted account.
  It has one section for every reader, one for the orch and one for the intake agent.
  The vetted comment count, which counts the pointer comments, now reaches the orch, which used to be told only never to count them itself.
  `role-intake.md`, the intake agent's prompt, the autonomy intake text and the `ly:board` skill point at it, and the skill keeps the verbs' payloads.
- **Where a build may not run.**
  The ban on building under `.scratch`, `.lym` and `_lym` stood in each engine's edit directive and again in the orch role.
  It is now the shipped `agents-file` entry `lym-build-places`, which every worktree's `CLAUDE.local.md` and `AGENTS.override.md` carry, and both copies go.
- **Settlement table.**
  The `release-draft`, `feature-note`, `research-note`, `note-remove-merge` and `vet-issue` rows now name the spec that holds their rule as their enforcement.
  `docs/overview.md` shows the same.
- **Guards.**
  The phrase table of `contracts/stencils/jobtexts_test.go` gains rows for the go-ahead rule, the vetted comment count and the build ban, so no new copy lands.

`PATTERN-heddle-instructions`, the heddle and board CLI package docs, `docs/overview.md`, and the instruction study's preamble and index entry are updated to match.
The study is now `acted-on`.

## Design decisions

- **One verb group for the policy.**
  A topic is a verb under `lym board policy`, not a top-level board verb, so the policy's topics are listed together in `--help`.
  Every policy verb and `entry-types` share one hub resolver, `specHubOf`.
- **The intake rules verb.**
  `rules` is added to the existing `intake` group by `withIntakeRules`, which keeps `internal/boardcli/cli.go`, a file over the length limit, from growing.
- **What stays in the skill.**
  The skill keeps the autonomy paragraph, which every reader of the skill needs, and the hub's own appended rules, which are its reason to exist.
- **The read-only command list is unchanged.**
  The new verbs are not added to the read-only command allow list: no read-only role needs them.

## To check by hand

- Run `lym board policy notes` and `lym board intake rules` in a hub worktree after the hub's specs are reconciled, and confirm each prints its spec.
- Render a worktree and confirm `CLAUDE.local.md` carries the "Build nothing under `.scratch`, `.lym` or `_lym`" section.

## Merge danger

**Door:** two-way
**Blast radius:** board
