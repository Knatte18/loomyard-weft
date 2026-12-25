verdict: fixed

## Parent changes

## Fixes

- `0d304b4ca` fixes `TestCLIForm_EveryCommand` in `cmd/lym`: the long help of `lym beam create` was 2074 bytes, over the 2000-byte cap, after the branch added the line on autonomy inheritance. The commit keeps that line and drops the sentence saying that dobby never starts a beam project, which the package doc of `internal/beamcli` already holds. No test changed. Tier 2 over `./cmd/lym` and `./internal/beamcli` then passed, 1010 of 1010 tests, run on the same tree before the commit.
