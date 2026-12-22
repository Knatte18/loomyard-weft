verdict: fixed

## Parent changes

## Fixes

- 86a77ce48: shortened the `decision add` help text, which at 2108 bytes broke the 2000-byte cap `TestCLIForm_EveryCommand` checks. The Describe row's limit stays there as one clause, and the package doc of `internal/loomcli` says that a change to the work is filed as a board note. Tier 2 of `./cmd/lym` and `./internal/loomcli` passes: 2490 passed, 0 failed, 0 skipped.
