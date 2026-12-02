verdict: fixed

## Parent changes

## Fixes

- 90c8f062c — `TestCLIForm_EveryCommand`: `lym gate test`'s Long was 2215 bytes against the 2000-byte cap; dropped the two `--host` lines, which the package doc and the flag's help line already state.
- 54b9ee765 — `TestCLIForm_EveryCommand`: `lym board upsert`'s Long was 2014 bytes; replaced the per-task beam key list with "every beam key but beam.account is per task".
- 6c771791c — `TestHelpSchema_LeafCommands/upsert`: 54b9ee765 removed the beam key names that test requires; restored the key list and instead dropped the help's flag section, which repeated the `--body-file` flag's own help line. Tier2 of `./cmd/lym` and `./internal/boardcli` passes.
