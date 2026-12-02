## Goal

```markdown
## Seen (2026-12-02)

On the farm, 13 `internal/battencli` tier1 tests that create a worktree on `auto` fail in `CreateWorktree` with `no account number is registered on this machine`.
They read the real `HOME` and `XDG_STATE_HOME` account registry, and the farm user registers no Claude account.
They pass on Neve, where the operator's registry exists.

## Idea

Those tests seed their own account registry and login under the test's own `HOME` and `XDG_STATE_HOME`, so they pass on any machine.
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-02): No test seam: the fix is internal/battencli's own TestMain

Decision: The defect is in the test binary's setup: TestMain left HOME at the machine's real home, so worktree creates on auto read the real Claude account dirs. The fix points HOME at a seeded home holding account 1 with a login. No production code changes, so no red-first test exists; the proof is the package passing on the farm, whose user registers no account.

Rationale: A test cannot fail on the merge base and pass with the fix when the fix is the test binary's own setup: on a machine with a login every test passes on both.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
