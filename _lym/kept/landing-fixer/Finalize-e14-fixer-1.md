verdict: fixed

## Parent changes

## Fixes

- `670f84f12` fixes `TestCLIForm_EveryCommand` and `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`: moves the `--from` and `--drops-create` paragraphs out of `decision add`'s Long help into the `loomcli` package doc, which already described both flags (adding the one missing fact, that `--by` and `--amends-plan` apply to every `--from` entry), so the help is back under its 2000-byte cap with the branch's tmux-tier paragraph kept in it; `decision.go` drops to 2372 lines and its ratchet entry is lowered to 2372. Both tests pass in tier2.
