## Goal

```markdown
A tented verb that reaches an inline reed builder no card routed fails there on the refused socket grant of the tent check, instead of refusing with the host shell as the way forward.
The sites come from `grep -rn "reedengine.New(\|shuttleengine.NewRunner(\|creelcli.HubStrands(" internal --include=*.go`, less the sites the tented-verbs-via-broker task routes.
Each should either build through `shuttleengines.Access` or refuse inside a tent, naming the host shell.

Inside the packages that task changes, with no card routing them:

- `internal/areacli/inside.go:271`, `lym area boot-session`.
- `internal/loomcli/wiring.go:707` and `:712`, loom's `wire`, whose in-process reed and runner serve armed verbs such as `lym loom run`'s `loomPreRun` (`internal/loomcli/arm.go:588`).
- `orchcli.BeamUp` and `orchcli.BeamDown`, which reach `internal/orchcli/cli.go:273` through `wireCLI` alone; only `commandOf`'s verbs are routed.
  Their callers are `internal/battencli/cancelcmd.go:433`, `internal/loomcli/pawlwiring.go:131` and `:230`, `internal/beamcli/cli.go:428` and `:533`, `internal/adoptcli/deps.go:143` and `internal/adoptcli/holdcheck.go:342`.

Outside those packages:

- `internal/tendercli/deps.go:422`.
- `internal/pairteardown/cancel.go:272` and `internal/pairteardown/reedsession.go:76`.
- `internal/adoptcli/check.go:486`.
- `internal/hubgeom/spawnorder.go:113`.
- `internal/slackcli/wiring.go:206`, through `creelcli.HubStrands`.
- `internal/beamcli/hubstop.go:66`, through `reedcli.DownReport`.
- Batten's arm in `internal/battencli/wire.go` (`:118`, `:1008`, `:1319`, `:1375-1385`, `:1661`), which the dobby drives on the host.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - beam-stop-all-no-refusal-to-caller (class scope, severity MEDIUM, open in rounds 1)
  - pairteardown-refusal-after-side-effects (class design, severity MEDIUM, open in rounds 1)
  - strand-broker-inprocessreed-rule-mismatch (class consistency, severity MEDIUM, open in rounds 1)
  - tender-hubdeps-swallows-prime-refusal (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
