verdict: fixed

## Parent changes

## Fixes

- 261d81417 — `TestModules_EveryTemplateKeyClassified/gate` failed because the gate module now reads `farm.transport` from the machine layer, as the decision record's Idea states; the test's `wantMachineKeys` for gate now lists `farm.transport`. Tier 2 run of the test in `./internal/configreg`: 38 passed, 0 failed.
