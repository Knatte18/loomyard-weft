# TestConfigOverRealHub board --set case fails now and then in a landing gate

`configcli-board-set-flake` · Task · bug, config · starting · Worktree-Create

Depends on: [`language-table-gate`](design-language-table-gate.md)

## Seen (board tidy 20261205T162940Z)

`TestConfigOverRealHub/hub-wide_board_--set_commits_in_the_Bolt_checkout` (tier2, `internal/configcli`) failed in the landing gate of `farm-rootmode-uidmap-refused` (`b2c5896f0`), and the landing went through on a rerun.

## Seen (board tidy 20261205T175408Z)

`TestConfigOverRealHub/hub-wide_fabric_--set_commits_in_the_Bolt_checkout` (`internal/configcli`) failed in the landing gate of `full-knock-off` (`335cd71f2`), and passed on a second run of the same head.
The later `area-access-probes` landing changed `internal/configcli/configcli_integration_test.go`.

## Idea

Find what the hub-wide `--set` cases race with and make them hold, or say why they cannot.
