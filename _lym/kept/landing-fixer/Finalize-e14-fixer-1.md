verdict: fixed

## Parent changes

## Fixes

- 90c8f062c — `TestCLIForm_EveryCommand`: `lym gate test`'s Long was 2215 bytes against the 2000-byte cap; dropped the two `--host` lines, which the package doc and the flag's help line already state.
- 54b9ee765 — `TestCLIForm_EveryCommand`: `lym board upsert`'s Long was 2014 bytes; the per-task beam key list now reads "every beam key but beam.account is per task". The test passes in tier2.
