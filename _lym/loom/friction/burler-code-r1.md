# Fixing code review round 1: cmd/lym cost budget

`lym gate test --tier 1` reported `cmd/lym` at about four times its CPU baseline, with every test passing.
The finding does not say what the baseline was measured on or whether the parent tip shows the same cost, so telling the change's share from an existing rise took an extra run with one line removed, and the cause is still unknown.
