---
round: 1
focus:
  - 'Environment across the tenter boundary: tenter passes on only the variables its policy keeps. For each wrapped path (gate tiers and build step, internal/cardverify/runner.go, internal/driftengine/steprun.go, internal/languageconfig/renamecheck.go, internal/hardencli/cli.go), list the variables lym sets for the child (gate slot holder and inherited slot, step env, env.yaml entries, build-server switches) and settle whether each still reaches the command, and what a nested lym gate test or drift run does if it does not.'
  - 'Nested starts: a gate test, red-first or card-verify call made from a shell that already runs inside tenter now makes a check start and refuses on failure. Settle whether those calls still work there, reading what internal/tenting Confinement.Check says about the callers it predicts a start for.'
  - 'Policy source with no hub: follow shuttleengine.CodeRunConfinement when the config layers name no Bolt checkout (tenting.ForAgent with an empty boltDir). Settle which policy directory tenter then reads, whether a file in the worktree can supply it, and how that compares with the Goal and with the removed internal/gatecli/tenting.go behaviour.'
  - 'Farm runs: resolveConfinement in internal/gatecli/run.go and redfirst.go now refuses the whole call. Trace where it sits relative to the local or farm choice and settle what a farm-only call does with the switch on and no usable tenter.'
  - 'What stays outside tenter: IsGateCall in internal/cardverify/runner.go now decides confinement as well as slotting. Settle which shell constructs a line can carry and still count as one gate call. Also check every construction of cardverify.Runner, the drift requests and websterengine.RenameTooling (including the nil Run default) for a path lym drives that carries no Confine.'
  - 'Process handling and directories with tenter between lym and the command: settle whether timeouts, tied-tree kills and scoped gate runs still reach the whole tree, and whether a check start from the worktree root holds for a command run from another directory.'
  - 'Tests: for each wrapped path in the Goal, settle whether a test fails if its wiring drops the confinement or if a Confine error lets the command run anyway, including the changed internal/loomcli/wiring_test.go and internal/hardencli/cli_integration_test.go.'
---

Seed focus for round 1, set from the Goal in the decision record and a read of the non-test diff.
These are questions to settle, not findings; the review is not limited to them.
