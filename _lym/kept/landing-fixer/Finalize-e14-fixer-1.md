verdict: fixed

## Parent changes

## Fixes

- `cbd758232` fixes `TestCLIForm_EveryCommand` in `cmd/lym`, where `lym gate farm pair`'s Long was 2390 bytes against the 2000-byte cap.
  The help drops the start script's fetch order and the setup script's keeper-window details, which the package doc's Farm section and `lym gate farm start`'s help already hold, and names the start as `lym gate farm start`'s.
  `lym gate test --tier 2 ./cmd/lym -- -run '^TestCLIForm_EveryCommand$'` passes: 22 passed, 0 failed.
