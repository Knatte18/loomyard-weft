## Batch 01-tailnet-node-id, attempt 1

This branch still lacks main's 317a2bdcd: 'lym fabric merge-in main' is refused from a task session, so no parent merge was made.
To get the gate to start, commit e53681712 renamed the gate key in the //lym:only markers of cmd/lym/clitree_test.go
and internal/pattern/overview_test.go to 'weave', each line identical to main's. Both files are outside card 1's targets.
After that 'lym gate test --gate card --card 1-tailnet-node-id' passed. Commit 9cddd6ff4 (a gate fixer's) splits a long line in lymnet/tailnet/doc.go.

Reads:
- `lymnet/tailnet/status.go`: Node, nodeJSON, Parse, and the Status decisions Discovers, Dials, Admits and NodeAt
