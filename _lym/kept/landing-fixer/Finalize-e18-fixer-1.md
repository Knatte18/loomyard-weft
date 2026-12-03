verdict: fixed

## Parent changes

## Fixes

- `daff3b5de` fixes `TestModules_EveryTemplateKeyClassified/gate`: it adds `farm.ssh` to the gate module's expected machine keys, since the task added `gate.farm.ssh` as a machine-layer key on purpose. With the fix, the tier-2 run of `./internal/configreg` passes, 225 of 225 tests.
