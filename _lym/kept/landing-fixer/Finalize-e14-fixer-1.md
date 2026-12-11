verdict: fixed

## Parent changes

## Fixes

- 86b216247 — `TestCLIForm_EveryCommand` failed because the long help of `lym beam describe` (2023 bytes) and `lym beam ready` (2079 bytes) passed the 2000-byte cap. Describe drops the sentence that repeated its `--draft` refusal. Ready drops the "naming the beam" and "beside the change description" details and the `lym beam land` cross-reference, and shortens its owner refusal line. Every refusal line is kept. The test passes in tier 2.
