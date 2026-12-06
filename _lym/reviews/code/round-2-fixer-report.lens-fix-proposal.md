Findings: none.

The python scoper loads with `gateConfigWithTwoTiers` tiers; `TestGoDriverDeps_CarryTheConfiguredNetworkWait` passes at tier 1 on the restored tree. The `""` rows deliberately expect a refusal.

Tool calls: 1. `lym gate test --tier 1 ./internal/loomcli -- -run TestGoDriverDeps_CarryTheConfiguredNetworkWait`, for a passing run on the restored tree.
No throwaway repositories.
