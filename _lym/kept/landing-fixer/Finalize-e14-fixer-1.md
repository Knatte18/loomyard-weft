verdict: fixed

## Parent changes

## Fixes

- d49880831 — `TestCLIForm_EveryCommand` failed because the help of `lym shuttle run` was 2088 bytes, past the 2000-byte cap; main's commit 4f3515fc8 added the API-error-death sentence that pushed it over. The output-file, unknown-model and API-error-death passages are reworded more tersely, keeping every fact they state. The test passes under tier2.
