## Goal

```markdown
## What was seen

lym calls tenter's library function `Restrict` (`internal/areaengine/launcher_linux.go`), not tenter's CLI,
so tenter's mount, network namespace and config approval never apply on lym's path.

## The change (operator, 2026-12-10)

The first step toward lym running under tenter:
lym mounts tenter's CLI nearly verbatim as `lym tenter`, as `lym quarry` mounts quarry.

- Bump `github.com/Knatte18/tenter` in `go.mod` to `v0.2.0` (commit `fef73e1`).
  Its package `github.com/Knatte18/tenter/cli` exports the CLI as a mountable Cobra command, `cli.Command`;
  a verb's exit status comes back as `*cli.ExitError`, and only `cmd/tenter` calls `os.Exit`.
- Mount that command under lym's root as `tenter`, every verb and flag as tenter defines them;
  `lym tenter <verb>` behaves exactly as `tenter <verb>`, and lym adds no behaviour of its own,
  except mapping a `*cli.ExitError` to lym's exit status.
- No change yet to how lym starts its sessions: the area keeps calling `Restrict` until the wrap-once work in the note on `_tenter/` in Bolt.
  If `v0.2.0` changed `Restrict` or its config types, keep the area building and behaving as before.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 2: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-2-review.md; fixer report: _lym/reviews/code/round-2-fixer-report.md.
  - tenter-mount-inherits-root-persistent-flags (class consistency, severity MEDIUM, open in rounds 1, 2)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

## Rulings

<!-- lym:ruling arbiter-r1-53e266 -->
- Ruled by arbiter on 2026-12-10, on finding F1, at round 1 at Code-Bouncer of run lym-tenter-verb: Option (a), accept the inherited root flags: the fixer rewrites the \`Mounted tenter command\` section of pattern/PATTERN-cli-cobra.md and the \`Design decisions\` bullet of _lym/landing/summary.md, dropping "with every verb and flag as tenter defines them" and stating that lym's root persistent flags -v/--verbose, --envelope, --json and -h/--help reach the subtree (-v and --envelope are accepted and do nothing there; --json prints cobra's plain help and exits 0 instead of tenter's 125 refusal), as tenter's cli package doc lets a host accept; no code change to the mount.
  Follow-up work outside the run, filed as the board note lym-tenter-verb-followup-53e266 (Keep lym's root flags out of the lym tenter subtree).
<!-- /lym:ruling arbiter-r1-53e266 -->

<!-- lym:ruling arbiter-r1-50513b -->
- Ruled by arbiter on 2026-12-10, on finding F3, at round 1 at Code-Bouncer of run lym-tenter-verb: Option (a), accept the gap: the fixer adds one line to the \`Mounted tenter command\` section of pattern/PATTERN-cli-cobra.md stating that lym's package initialisers still run in the subtree's processes, the hidden role processes included, among them the logger opening and creating LYM_LOG_FILE when it is set; internal/logger is not changed in this run.
  Follow-up work outside the run, filed as the board note lym-tenter-verb-followup-50513b (Open LYM_LOG_FILE lazily in the logger).
<!-- /lym:ruling arbiter-r1-50513b -->
