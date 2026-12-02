verdict: fixed

## Parent changes

## Fixes

- a3d8b5061 — `TestModules_EveryTemplateKeyClassified/claude` now expects claude's LocalDenied to hold `account_letters` and `account_numbers` and its MachineKeys to be `[account_numbers]`, the classification D3 and the PATTERN-config-layers constraint give: `account_numbers` is a Machine key and `account_letters` is refused in the worktree layer. The tier 2 gate on `./internal/configreg` passes, with 207 passed and 0 failed.
