## Goal

```markdown
## Seen

A tented session reaches the farm listener's unix socket. The listener (internal/farmlisten/socket.go) does not check the worktree a LeaseRequest names against the connecting process: it is a free-text label for the queue report. A RunRequest carries the caller's own shell lines, which the listener relays as sent, checking only the toolchain version. TestSocket_TentedPeer in internal/farmlisten pins what a tented peer gets today.

## Idea

Read the peer by SO_PEERCRED and refuse a LeaseRequest whose worktree is not the peer's own. Have the listener render a tier's commands from the hub config for that worktree, so a request carrying its own command lines is refused. Both change the socket protocol and gateslot's lease path. A tented session can already run any code on the farm through its own tree's tests, so weigh what the command check bounds against the farm sandbox before taking it on.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-13): Worktree check only for tented peers, placed by the strand broker

Decision: Check a LeaseRequest's worktree only for a tented peer (another network namespace than the listener's, as creel judges). Place the peer through strandbroker.Place over the hub's reed panes and identity records, and refuse a tented peer that places nowhere or names another worktree. Untented peers stay as today. farmlisten takes the placement through an Options seam so its tests fake it.

Rationale: The peer's cwd from SO_PEERCRED is the peer's own choice and proves nothing; the identity record bound to its pane is outside every tent. An untented process of the user can already do anything, so checking it bounds nothing.

### Added after Discussion (parent, 2026-12-13): Do not render tier commands in the listener

Decision: Decline moving the tier command rendering into the farm listener. Record the weighing in farmlisten's doc and PATTERN-gate-farm, and keep the toolchain check as the one run-request check.

Rationale: The entry asks to weigh the command check against the farm sandbox first. Rendering in the listener bounds nothing the sandbox does not: the peer's own tree's tests run any code there anyway.

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farmlisten-peer-held-by-pid-only (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
