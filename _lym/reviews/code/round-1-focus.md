---
round: 1
focus:
  - "internal/farmserve/update.go and serve.go: does the update path run only after a passed token proof, replace only the server's own binary, and write the new binary and previous binary under the install directory without a path-traversal or partial-write hole?"
  - "internal/farmserve/update.go: the swap sequence (write, --probe, keep own as previous, put new in place, re-exec with the same pairings) only starts once no run is active, and a failed probe leaves the old server running with the cause and the farm down for that caller until its build changes."
  - "internal/farmserve/update.go and scheduler.go: the pending update grants no new request of any caller, no run is granted to a caller of another build id, and the one-update-per-10-minutes bound holds, including across a failed probe and a re-exec."
  - "internal/farmserve restart and swapped start: a new server whose start probes fail execs the previous binary, the previous binary stays until the new server has connected once, and a failure in that rollback path cannot leave no server binary."
  - "cmd/lymfarm/main.go and the --probe flag: the probe runs every start probe plus the handshake self-check over a fixed in-memory token, prints the handshake version, and exits with distinct codes for a machine fault versus a binary fault, as D7 states."
  - "internal/farmlisten/update.go and provision.go: the caller hashes the lymfarm beside its lym at each connect, sends it only when the hello build id differs, and reports the farm down with the farm's cause; check the frozen handshake and update frames in internal/farmwire are not changed in shape."
  - "Test coverage against the D7 acceptance criteria: update_integration_linux_test.go and the farmlisten tests cover another-build update and re-exec then a served run, a dirty-tree-only difference, a second caller refused during a pending update, a failed probe, and the post-swap start-probe failure rolling back to the previous binary; check each test asserts independent values and none is tautological or duplicates another."
  - "Repository rules: paths named only in internal/lymdirs, spawns logged and waited on, long-lived loops waking at most once a second, no tooling names in new docs or comments."
---

Seed focus from the decision record's D7 and its acceptance criterion.
