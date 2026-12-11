## Goal

```markdown
## Seen

tenter's lym-agent policy grants a tented session connect on Bolt's farm listener, by design (ten:orch, 2026-12-11).
What the listener then accepts is lym's to test, not tenter's.

## Idea

A test connects from a tented session to the farm listener and checks that it accepts only a gate tier request for the caller's own worktree.
A request naming another worktree, a raw command or a config change is refused.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-11): Pin what the listener refuses today; the worktree and command checks go to a note

Decision: Option A: test from a tent-like peer that only a lease request opens a connection, that unknown or config-like kinds and a wrong protocol are refused or closed, and pin that. Do not build peer or command enforcement in this run; file the peer-worktree check (SO_PEERCRED against the LeaseRequest's worktree) and the listener-rendered commands as one board note in project closed-area.

Rationale: A tented session can already run any code on the farm through its own tree's tests, so refusing raw commands bounds little; the farm's sandbox is the real bound. Option B changes the socket protocol and gateslot's lease path, far past this task's size.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
