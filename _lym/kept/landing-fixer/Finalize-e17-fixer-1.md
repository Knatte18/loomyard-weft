verdict: fixed

## Parent changes

## Fixes

- `e1c53a419` fixes `TestModules_EveryTemplateKeyClassified/landing`: `internal/landingshed/config.go` now classifies `batch_restart_min` in `ConfigSpec`'s Categories map as `CategoryCrossPair`, matching `batch_max` and `batch_wait_min`, since a joining run stops a gate that another pair's leader runs on the parent. Tier 2 passed on `./internal/configreg` and `./internal/landingshed`: 1415 tests ran and none failed.
