## Goal

```markdown
## What happens

`lym fabric pull` in the loomyard prime runs for minutes at one full CPU core, while a plain `git fetch` of the same warp and weft takes about 2 s.
A run stopped by `timeout 90` had used 66 s user and 27 s sys and had not finished.
On osl46, where Cortex XDR scans every file opened, getting and deploying lym took about 30 minutes (operator, 2026-12-14).

## Trace

`lym fabric pull -vv` spawns 22 `merge-base` calls in the warp, then `config`, `remote` and `fetch` twice in `_bolt`, then two `rev-list` calls in `_bolt`.
After the second `rev-list` no git process is spawned at all: lym computes in process.
While it does, it holds `_bolt/.lym/locks/board.lock` and `loomyard-weft/.git/worktrees/_bolt/lym-push.lock`, so other lym verbs in the hub stall behind it.
`/proc/<pid>/io` showed `rchar` 573 MB with `read_bytes` 45 MB, so it reads object data from the page cache over and over.

## Cause

`readEndedStep` in `internal/fabricengine/replay.go`, on its `FieldEndedHistory` read,
calls `gitrepo.Repo.Log` with a `PathPrefix` on the ledger file:
a go-git walk that decodes every commit on the Bolt's first-parent chain and diffs its trees in process,
before the ended-set decision looks at the first commit.
`internal/gitrepo/firstparentreads.go` already says that such a walk takes tens of seconds where git's takes a fraction of one.

The board branch on origin is already folded by `fabric.bolt_squash` (on for this hub) to about 6,800 first-parent commits.
The checkout on osl46 still held the unfolded chain of 44,353, being 854 commits behind origin,
so the walk ran over the old history before its realign.
Folding shortens the walk but does not bound it: the branch gains a commit per board write.

## Fix

- Read the ledger file's history with git's own path walk, `git log --first-parent --format=%H <tip> -- <file>`, not go-git.
- Read it newest first and stop as soon as every slug asked about is decided, rather than reading the whole history up front.
- Do not hold the board lock and the push lock across that read.

## State when seen

- loomyard warp at `64fee3ed7`, 65 commits behind origin.
- `main-weft` 854 commits behind origin and 0 ahead.
- lym binary built from `64fee3ed7`.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-14): Keep the ended read under the locks, bounded

Decision: Fix bullet 3 is dropped: the ended-set read stays under the board lock and the push lock, with no pre-lock split of BoltPullRule. In its place the walk must stay bounded under the locks: a slug the ledger never held must not walk the ledger file's whole first-parent history. Stop the walk once it passes the history any slug of the local Bolt commits ahead of upstream can appear in, such as the oldest of those commits' parent, and read an undecided slug as not ended; if no such bound holds, do the pre-lock split after all.

Rationale: Narrower reading: the paged read fixes the cause, and a pre-lock split redesigns the replay rule. The answerer showed the walk is unbounded for a never-held slug, such as a run created locally and not yet pushed, which would bring back the spin under the locks.

### Added after Discussion (parent, 2026-12-14): Pre-lock split once the floor bound fails

Decision: Split BoltPullRule ahead of the locks: the floor at the oldest local commit's parent does not bound the walk for a stamped run origin pruned before the floor and a local commit re-adds. No commit-date bound; no unbounded walk under the locks.

Rationale: The record's fallback names the pre-lock split when no bound holds; a commit-date bound adds a clock and a margin the record does not state, and the Rationale rejects the unbounded walk.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - F7 (class decision, severity MEDIUM, open in rounds 2)
  - history-paging-and-floor-wiring-untested (class scope, severity MEDIUM, open in rounds 1, 2)
  - no-floor-without-single-outside-parent (class decision, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-df9c95 -->
- Ruled by arbiter on 2026-12-14, on finding F4, at round 1 at Code-Bouncer of run fabric-pull-spins-after-rev-list: Accepted gap: the decision record's pre-lock-split fallback applies only where the floor cannot bound the walk for the board's ordinary local commits. The F4 shapes (a head with no shared history and no twin, or two local lines on distinct outside first parents) keep the paged git walk unbounded, as the change description states, and need no pre-lock split and no code change.
<!-- /lym:ruling arbiter-r1-df9c95 -->

<!-- lym:ruling parent-934ac2 -->
- Ruled by parent on 2026-12-14, on finding F4: Accept the unbounded walk for local commits with no single first parent outside them, a head sharing no history with origin or two lines with distinct outside parents, as the change description names under Design decisions; no pre-lock split. These shapes are rare, and the bounded walk covers every ordinary pull.
<!-- /lym:ruling parent-934ac2 -->

<!-- lym:ruling arbiter-r2-cd8379 -->
- Ruled by arbiter on 2026-12-14, on finding F7, at round 2 at Code-Bouncer of run fabric-pull-spins-after-rev-list: Accepted gap, as rulings arbiter-r1-df9c95 and parent-934ac2 state: a head sharing no history with origin, or two local lines on distinct outside first parents, keeps the paged git walk unbounded. These shapes need no pre-lock split of BoltPullRule and no code change.
<!-- /lym:ruling arbiter-r2-cd8379 -->
