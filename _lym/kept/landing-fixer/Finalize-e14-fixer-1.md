verdict: fixed

## Parent changes

## Fixes

- 206996641 fixed `TestCLIForm_EveryCommand`: the help of `lym gate farm pair` was 2315 bytes against the 2000-byte cap on Long. The setup script's root steps and the unread-toolchain detail moved into a `# Farm pairing` section of the `internal/gatecli` package doc, and the help keeps a short sentence on each. The test passes in tier 2.
