verdict: fixed

## Parent changes

## Fixes

- fee46af83 — `TestModules_EveryTemplateKeyClassified/claude` expected claude's old key lists; D8 makes `claude.pacing` a Machine key, so the test now lists `pacing` among claude's locally denied keys and its machine keys. The tier2 gate on `./internal/configreg` passes.
