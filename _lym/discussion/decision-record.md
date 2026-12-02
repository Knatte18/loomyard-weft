## Goal

```markdown
## Seen (2026-12-02)

`account-usage-ledger`'s Code-Review round 1 found that the status line's `--kind` is the strand's role segment, such as `darn` or `<prefix>-<seat>`, not the row name its D7 asks for, such as `Darn-Write`.
`shuttleengine.Spec` carries no row name, so `sessionKind` in `internal/shuttleengine/claudeengine/statusline.go` can only return the role.
The docs, the `--kind` flag help in `internal/claudecli/cli.go`, `claudeengine/doc.go`, `StatusLineCall.Kind`, `ledgerEntry.Kind` and `docs/reference/claude-accounts.md` say row name.
The orch accepted the round with the finding open, since the fix reaches packages outside that task.
The account forecast reads the ledger by kind, so its groups are coarser than meant: every darn row records `darn`.

## Idea

Add a row-name field to `shuttleengine.Spec`, fill it wherever a run spawns a producer, perch or fixer
(seatengine and the darn, drift, landing, loom and shed adapters, the gate fixer, the tackler, webster),
and have `sessionKind` return it first, then `orch` for an orch, then the role.
The docs that say row name then hold.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - row-name-unset-at-three-spawn-sites (class design, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
