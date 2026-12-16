verdict: fixed

## Parent changes

## Fixes

- `47014533d` — cut the help page of `lym gate farm pair` below the 2000-byte cap that `TestCLIForm_EveryCommand` pins (it was 2226 bytes), and moved the detail on handing the pairing to further peers into the package doc in `internal/gatecli/farmdoc.go`. The test is unchanged and passes in tier2.
