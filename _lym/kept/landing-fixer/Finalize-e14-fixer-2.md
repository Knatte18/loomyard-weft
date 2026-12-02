verdict: fixed

## Parent changes

## Fixes

- fee46af83 — `TestModules_EveryTemplateKeyClassified/claude` expected claude's old key lists; D8 makes `claude.pacing` a Machine key, so the test now lists `pacing` among claude's locally denied keys and its machine keys. The tier2 gate on `./internal/configreg` passes.
- a826ad988 — `TestCLIForm_EveryCommand` refused `lym beam status`'s long help at 2437 bytes against the 2000-byte cap; the long help now keeps one line each for the accounts, adopt_checks and adopt sections, and the package doc holds their detail. The tier2 gate on `./cmd/lym` passes.
