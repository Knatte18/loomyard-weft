## Goal

```markdown
## Seen (board tidy 20261205T175408Z)

`TestAttachLine_EndsOrKeepsTheShellByAttachStatus/a_stub_exiting_0_ends_without_the_shell` (tier2, `internal/termwindow`) failed in the landing gate of `area-access-probes` (`bbfccc5a6`), and passed on a second run of the same head.

## Idea

Find what the case races with and make it hold, or say why it cannot.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-05): No test seam: the ETXTBSY race needs a concurrent fork during the stub write

Decision: Red-first does not apply. The fix writes each stub before t.Parallel(), so no sibling subtest forks while a stub is open for writing.

Rationale: The flake is ETXTBSY: a sibling subtest's fork inherits the open write and the stub's exec fails with status 126 (gate logs 20261205T172758Z-tier2-1858383 and 20261205T174808Z-tier2-2266752). It needs another goroutine forking during the write, so no test fails deterministically on the merge base.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
