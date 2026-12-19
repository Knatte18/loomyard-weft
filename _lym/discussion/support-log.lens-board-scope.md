```yaml
lens: board-scope
outcome: reported
```

Task: the board-scope review of the test-cut-cli-misc decision record and support log.

**Findings**

1. MEDIUM, class `decision`. Concerns D7 and the `lymnet/farmserve` figure.
   - Summary: the entry's done-when asks for each package's tier1 git calls before and after. For `lymnet/farmserve` the record states them as not measured.
   - Evidence: the entry body says "The change description gives each package's test lines and tier1 git calls before and after." The network module's test main prints no cost line, so no lym verb reports the figure. The writer recorded this as a self-pick (Q4), but it trims a done-when point.
   - Question for the parent: is "not measured" acceptable for `lymnet/farmserve`? The alternative is a measure such as counting git calls through a trace, which this task would then have to supply.

2. LOW, class `design`. Concerns D8 and the guard allowlists.
   - Summary: D8 has the lists of `cmd/lym/filelength_test.go`, `cmd/lym/daemonwakeups_test.go` and `cmd/lym/networkmodule_test.go` follow the cut. It says nothing of guard allowlist entries keyed on a test file of the six packages that the cut moves, merges or deletes, such as the exemptions in `cmd/lym/tiersleep_test.go` or `cmd/lym/cwdmutation_test.go`.
   - Evidence: the sibling run `test-cut-loom-plan` states this rule. Its D8 says a guard's allowlist entry keyed on a test file the cut moves or removes is kept true, and gives `cmd/lym/tiersleep_test.go` as the example. This record's D6 keeps "allowlists ... as they are, bar D8's edits", yet D8 lists no allowlist edit. The test-cut runs therefore differ on a shared guard file.

3. LOW, class `consistency`. Concerns the Open risks line on the peers' `cmd/lym` edits.
   - Summary: the risk line names `test-cut-shuttle`, `test-cut-dobby-batten` and `test-cut-reed`. It leaves out `test-cut-loom-plan`, which edits allowlist entries in `cmd/lym/tiersleep_test.go`, and `test-cut-shed`, which depends on `cmd/lym/treesitterlink_integration_test.go`'s allowed links staying true.
   - Evidence: the grep of the peer records showed `test-cut-loom-plan` lines 166 and 225, and `test-cut-shed` lines 85 and 203. D6 folds `cmd/lym/treesitterlink_test.go` with `cmd/lym/treesitterlinkfindings_test.go`. Only the self-tests fold, so the integration guard's list is untouched, but the merge-conflict risk on `cmd/lym/tiersleep_test.go` also covers `test-cut-loom-plan`.

**Goal points of the entry**

- Map each package's rules: met (D2, and D1 for `cmd/lym`).
- Move each rule into a pure function with a table test: met (D2). `cmd/lym` is fold-only, which the entry allows ("may conclude that a package needs no rule move and only a fold").
- One shared rig per package and a few broad flows: met (D3, D4). `cmd/lym` gets no rig, which fits its fold-only verdict.
- Delete covered narrow tests, re-checks of a lower package, wording pins and past-finding tests: met (D5, D6).
- Delete unused helpers and fixtures: met (D5).
- Done when, no rule left untested: met (D2, D5 and D6 acceptance criteria).
- Done when, test lines and tier1 git calls per package before and after: partly met, see finding 1.
- Done when, every gate passes: met (D1 acceptance).
- How to run it, one subagent per package in the plan's batches: met (Notes for the plan writer).

**Entries, peers and parent commits checked**

- `test-cut-dobby-batten`: no conflict. It rules `internal/beamcli` out of its scope, so this task owns it. Its unset field in `internal/beamcli/dobbydeps.go` overlaps D2's rule moves out of that file as text only.
- `test-cut-shuttle`: no conflict. It edits `cmd/lym/filelength_test.go` ratchet entries, and the record already names that risk.
- `test-cut-reed`: no conflict. It edits allowlists in `cmd/lym/tiersleep_test.go` and `cmd/lym/cwdmutation_test.go`, and the record names that risk.
- `test-cut-loom-plan`: no design conflict. It edits allowlists in `cmd/lym/tiersleep_test.go` and the record does not name it (findings 2 and 3).
- `test-cut-shed`: no conflict. It relies on the tree-sitter allowed-links list, which D6 keeps.
- `test-cut-board-creel-slack` and `test-cut-webster`: no mention of the six packages, so no conflict.
- `test-growth-guard`: no conflict. Its count baseline allows each package's falling net count, as the record says.
- `git-reads-in-process` and `tent-policy-agent-cache`: their changed paths and touches do not reach the six packages, so no conflict.
- Parent commits: `lym loom peers` lists none.
- The `test-cut` project entry: consistent with the record.
- `internal/driftcli`, `internal/orchroute` and `internal/beamsetting`: no board entry owns them, and the record keeps them out of scope. The `internal/driftcli` note question is correctly put to the parent.

**Decision notes**: the board shows no `Decision for test-cut-cli-misc:` note and the record holds no `Added after Discussion` entries, so there was none to read and none I could not reach.

**Tool calls**

- One grep of the six sibling test-cut records under `/home/knatte/Code/loomyard-LYMHUB/test-cut-*/_lym/discussion/decision-record.md` for the six packages and the `cmd/lym` guard files. My context held only an earlier grep that left out `test-cut-loom-plan` and `test-cut-shed` and the `cmd/lym` guard file names, and covered the records only partly.
