```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that every refusal, way forward, step, row and test the fix introduced can be carried out from the state it names and makes progress.

**Ways forward checked:**
1. D3 start refusal over host-side processes → `lym area stop`, then `lym area start`.
2. D3 `lym area stop` widened to end the host server, the `runproc` processes and the creel daemon.
3. D2/D7/D8: a refusal over a hub whose area file is gone → `lym area stop`.
4. D7: refusal of a canonical cwd under an area root, "with the same way forward".
5. D7/D13: the `window`-started attach takes the hub from its arguments and refuses a mismatched key or a non-direct child.
6. D9: `kill-scope` and `cap-memory` refusals.
7. D13: `lym area deploy` refuses a commit not yet on the fetched branch → wait for the landing's push, then run again.
8. D13: the confirmation step.
9. D14 Stage 1: the Land row skips the deploy and names the hand route.
10. D3: the `legacy_tiocsti` refusal.
11. The new and retiered criteria: D3 host-process and symlink, D5 refresh, D6 rename, D8/D2 removed area file, D9 gate, D11 background push, D12 forwarding file, D13 symlink swap.

**Findings:**

- **MEDIUM** (D13 `deploy` bullet: "It refuses a commit not yet on the fetched branch, naming the way forward: wait for the landing's push, then run `lym area deploy` again.")
  - Summary: waiting is the only way forward, and for a pending commit that will never reach `deploy_branch` it leads nowhere.
  - Evidence: D13 lets any area process record a pending deploy through the verb. The same refusal now covers a commit "not on it", which the D13 criterion still asserts ("refuses a commit not on it, naming the wait for the landing's push").
  - Such a commit can be one an agent recorded or a landing whose push is later rejected. The record states no way to clear or replace a pending deploy, so the operator re-runs `lym area deploy` forever.
  - The refusal should tell a commit that is not yet pushed from one that cannot arrive, or name how to drop the pending record.

- **LOW** (D3 `legacy_tiocsti` refusal: "It also refuses, naming it, when `/proc/sys/dev/tty/legacy_tiocsti` reads 1", and the D3/D15 criterion "refuses naming `legacy_tiocsti`".)
  - Summary: this refusal names the setting but no way forward.
  - Evidence: the sibling kernel refusal in the same bullet names one: "with the way forward to boot a kernel of Linux 7.1 or later". Here the operator is told what is wrong but not to set `dev.tty.legacy_tiocsti=0`.

- **LOW** (D3 `lym area stop`: "it kills the tmux server answering on the host socket with `kill-server`, and ends the processes the hub's `runproc` records … and the creel daemon".)
  - Summary: run from a pane of the hub's own host server, `lym area stop` kills its own shell first and leaves dobby and the creel daemon alive.
  - Evidence: before the area is first started, the operator is typically working in exactly that host server. D3 says `lym area start` runs "from a host shell" but sets no such condition for `lym area stop`, and the bullet lists `kill-server` ahead of the `runproc` ends.
  - A second run from Konsole does recover, but nothing names that step. Ending the server last, or stating that `lym area stop` runs from a shell outside the hub's server, closes it.

- **LOW** (D7: "and it refuses a canonical cwd under any area root `lyma-<uid>-*` (D6), which agents write, with the same way forward.")
  - Summary: the way forward cannot be followed from that cwd, and it is unclear whether exempt verbs pass.
  - Evidence: "run it from a shell window of the hub's server" names no hub. An area root's name carries only a hash of the hub path, so a host shell sitting there is not told which hub's server to use. The text also leaves open whether `lym area stop` or `lym reed attach` refuse there, since the check runs "ahead of every other root-level step" and the exemption list is stated per hub.

No further tool calls made.
