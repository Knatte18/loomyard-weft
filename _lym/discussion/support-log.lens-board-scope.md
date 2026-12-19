```yaml
lens: board-scope
outcome: reported
```

The record fits the board: I found no contradiction with any entry, peer, decision note or parent commit, and one LOW finding about an inaccurate scope claim.

**Findings**

- **LOW — `## Scope`, Out.** The record says the sibling test-cut tasks own the reed tests in other packages, and for some of those packages no sibling claims them.
  - `internal/standalonegeom` appears in no test-cut entry's `touches`.
  - `internal/pairteardown` is in `test-cut-landing-fabric`'s list.
  - `internal/creelcli` and `internal/loomcli` are presumably covered by `test-cut-board-creel-slack` and `test-cut-loom-plan`, going by their titles. I did not read either entry's `touches`.
  - Keeping those packages out is still right, since this entry touches only `internal/reedengine` and `internal/reedcli`. The fix is to drop the ownership claim or limit it to the packages a sibling lists.

**Goal points of the entry**

- Map each package's rules: met by D2 and D3.
- Move each rule into a pure function with a table test, in the package or a core package beside it: met by D1 (in the package), D2 and D3.
- One shared rig per package and a few broad flows: met by D4, D5 and D6.
- Delete covered narrow tests, re-checks of a lower package's rule, and tests that pin wording or one past finding: met by D7. D7 keeps only critical past faults, as rows or subtests, which follows the test-economy rule and does not contradict the entry.
- Delete helpers and fixtures nothing uses: met by D7 and the acceptance criterion on unused helpers.
- Discussion may conclude a package needs only a fold: not used, and nothing requires it.
- Done when no rule is untested: met by the first acceptance criterion.
- Done when the change description gives test lines and tier1 git calls before and after per package: met by D8, which adds the tier2 counts on top.
- Done when every gate passes: met by an acceptance criterion.
- How to run, one subagent per package in the plan's batches: carried in Notes for the plan writer.

**Entries, peers and commits checked**

- `test-cut` (the project): no conflict.
- `test-cut-shuttle`: no conflict. It touches `internal/shuttleengine`, and the record leaves that package's reed-panes pinning tests alone.
- `test-cut-webster` and `test-cut-board-creel-slack`: no conflict. Their packages are out of this record's scope.
- `test-cut-cli-misc` touches `cmd/lym`: no finding. The record edits only the reed path lines in `cmd/lym/tiersleep_test.go` and `cmd/lym/cwdmutation_test.go`, which is a shared bookkeeping line.
- `test-cut-landing-fabric` touches `internal/pairteardown`: no conflict, since the record excludes that package.
- `test-cut-dobby-batten` touches the dobby and batten packages: no conflict.
- Peer `tent-policy-agent-cache`: no conflict. The writer found no reed path in its record or plan.
- Peers `git-reads-in-process`, `loomcli-pair-beam-git-cut` and `baseline-stale-branch`: no conflict. No changed path is under `internal/reedengine` or `internal/reedcli`. `baseline-stale-branch` edits `pattern/PATTERN-test-speed.md` and `internal/gatecli/budget.go`, and D8 relies only on `lym gate report`'s `package_costs`, so it is unaffected.
- Parent commits: `lym loom peers` listed none.

**Decision notes**

- No `Decision for test-cut-reed:` note is on the board, and the record has no `Added after Discussion` entries.

**Further tool calls**

- One call: `lym board get` for `test-cut-cli-misc`, `test-cut-landing-fabric` and `test-cut-dobby-batten`, to read their `touches`. My context held only their titles.
