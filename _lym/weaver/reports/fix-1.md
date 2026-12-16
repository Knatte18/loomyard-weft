# Fix 1

Committed as `9add54fd6`. `lym gate test` passes for `./internal/shuttleengine/claudeengine`, `./internal/configreg`, `./cmd/lym` and `./internal/gatecli`.

## Fixed

- `cmd/lym` `TestCLIForm_EveryCommand`: the `lym gate farm pair` Long ran 2142 bytes against a 2000 cap.
  I dropped the sentence about a barred peer choice from `internal/gatecli/pair.go`.
  The package doc in `internal/gatecli/farmdoc.go` already states it.
- `configreg` `TestModules_EveryTemplateKeyClassified/gate`: `gate.farm.peers` is a machine-category key by design (card 2).
  I added `farm.peers` to the expected gate machine keys in `configreg_test.go`.
- `claudeengine` settings tests:
  - Card 4's `peer-grant` shell-guard row adds one Bash deny, which is intended.
  - I raised the expected counts: `PreToolUse` 13 to 14, and the Bash denies 12/12/11 to 13/13/12.
  - `TestBuildSettings_AgentWorktreeGuardAndForkGuard` now sorts `peer-grant` out of the fork-guard entries and asserts exactly one of it.
  - I regenerated `testdata/settings-golden.json` with the test's own `-update` flag.
  - This covers `DenyToggleMatrix`, `WritesArtifactsAndReturnsConsistentLaunch`, `AgentWorktreeGuardAndForkGuard` and `MatchesGolden`.

## Left

- `internal/tenting` `TestAgentPolicy_MatchesTenterLymAgentTestData` (tier1).
  Card 9 added the grant `lym-state-peers` (`~/.local/state/lym/peers`, read) to `internal/tenting/agentpolicy/grants.yaml`.
  The required tenter version (`v0.7.1-0.20261215110401-37bce16a5b99`) holds no such grant in `cli/testdata/lym-agent/grants.yaml`.
  No tenter version in the module cache holds it either.
  Two ways to clear it:
  1. Add the grant to tenter's lym-agent test data, then bump the tenter requirement in `go.mod`.
  2. Drop the grant from lym's policy. A tented gate call then cannot read the sender record, which breaks the plan's "Tented gate calls" decision.
  I changed neither: the first needs a change in another repository, and the second drops behaviour the plan intends.
  I did not run this test, since the gate runs tier0 here and the test is tier1.
