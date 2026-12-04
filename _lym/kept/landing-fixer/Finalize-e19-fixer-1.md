verdict: fixed

## Parent changes

## Fixes

- aed1cbf06 — `TestModules_EveryTemplateKeyClassified/gate` expected gate machine keys without `farm.slots`, which commit 3ac6980ff deliberately classifies as a machine key; the expected list now holds it, and tier 2 passes on `internal/configreg`.
