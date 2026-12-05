# TestConfigOverRealHub board --set case fails now and then in a landing gate

`configcli-board-set-flake` · Task · bug, config · draft

Depends on: [`language-table-gate`](design-language-table-gate.md)

## Seen (board tidy 20261205T162940Z)

`TestConfigOverRealHub/hub-wide_board_--set_commits_in_the_Bolt_checkout` (tier2, `internal/configcli`) failed in the landing gate of `farm-rootmode-uidmap-refused` (`b2c5896f0`), and the landing went through on a rerun.

## Idea

Find what the case races with and make it hold, or say why it cannot.