---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Took the proposal's split of shared and own hubs, with three corrections from the code. The daemon log truncation subtest uses t.TempDir() and no hub (internal/creelcli/cli_test.go:1889-1891), so it keeps its own temp directory, not a hub. Each hubs subtest records hubs of its own into a fresh registry from newRig (cli_test.go:378) and asserts on the listing, so each hubs step keeps a fresh registry and the hubs it records, not one shared second hub. The cross-hub step copies its second hub through internal/hubforge itself, as addHub does today, since D4's rig holds no hub builder."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "Marked moves and folds as proposed. loopWait and operatorMentions.due are pure but no test calls them directly, so D3 says they each gain a table with no production edit, rather than citing rows in TestChannelMap for them; TestChannelMap's rows cover PruneThreads alone (channelmap_test.go:144). The unverified remaining families were checked by their functions' signatures and stay moves, naming the functions that hold each decision."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "Replaced the sentence as proposed, citing SetOwners's branch at ownerset.go:190 and commitBoardWriteAndPush's at registrysetter.go:177, where the code has them. The self-check added that those rows run serially, since the cases use t.Setenv (statuspushed_integration_test.go:190, :212) and the writer flows run under t.Parallel; the D3 criterion now admits rows of a named D5 flow."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed-differently
    reason: "unboundedWaitFiles lists files holding an unbounded wait or its driving loop (cmd/lym/daemonwakeups_test.go:25), so only a new file that takes the wait or loop itself joins the list; a pure decision moved out of a loop joins none. Scope In names that file edit too."
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed-differently
    reason: "Added the precedent as proposed, but the proposed bound, never a helper the exported surface already reaches in a tier0 test, forbids every table in internal/creelengine and internal/slackengine, whose moved rules all have tier0 surface tests today (for one, knockoffmention_test.go:17 reaches operatorMentions.due). The bound now reads: a table covers a decision over read facts, the narrow surface cases it replaces go under D6, and a helper with no decision stays tested through its surface."
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Round 1 fixer-report — discussion

## Changes

All edits are in `_lym/discussion/decision-record.md` unless the support log is named.

- F1 (fixed differently): D5's `internal/creelcli` bullet now says the steps on one hub share its daemon, socket and journal, since `hubgeom.CreelGeometry` derives them from the hub path.
  Pair-scoped steps share one hub and daemon.
  The cross-hub step copies its own second hub, each `hubs` step keeps a fresh registry, and the journal and shortname steps keep their own hubs.
  The daemon log step keeps its temp directory.
  The per-step daemon clause and its rationale are gone, and the D5 criterion matches.
- F2: D6 Bound, D8's map bullet and the D6 criterion now name each deleted top-level test, subtest and table case, with the examples the finding lists.
- F3: the merged sync flow lives in `internal/boardengine` (D5). D7 drops `boardtest`'s cap, says why, and its criterion counts three caps.
- F4 (fixed differently): D3 marks each family as a move or a fold, with the functions and tests the finding names.
  `loopWait` and `operatorMentions.due` gain a table with no move.
  The remaining families name the functions that hold their decision, and D3 records that they were checked.
  The D3 rationale now covers both moves and folds.
- F5: D3's `internal/creelcli` entry states that the package has no rule move, quoting the board entry. The support log's bound-breaker 5 line is corrected.
- F6 (fixed differently): the `skipenv.go` sentence is replaced. The skip cases become serial rows of D5's writer flows, `TestApplySkipEnv` stays, and the D3 criterion admits flow rows.
- F7: D4 states `internal/creelcli`'s exception and keeps the tier3 smoke helpers unchanged. The D5 bullet and the D4 criterion name the exception.
- F8: D7's Bound states what the cap counts and what it misses, and that D8's git-call figure and the cost baseline bound those paths.
- F9: Scope In names the ratchet entry of `internal/creelengine/verbs.go`, and Constraints adds PATTERN-file-length.
- F10: D9 names the two intake holders, `TestPeerProcess_OtherNetNamespace`, `TestCreelStore_DeliverySeamImports` and `TestDaemon_Lifecycle`.
- F11 (fixed differently): D3 keeps moved wait, backoff and retry rules in their listed loop files. Only a new file that holds a wait or loop joins `unboundedWaitFiles` and the PATTERN line, and Scope In names that edit.
- F12: D8 reads the figure at once from the running machine's row and re-runs on a later `measured` time or another host. The fix-way-forward fork confirmed that a `latest` row carries `host` and `measured`.
- F13 (fixed differently): D1's rationale cites PATTERN-loom-core's goto guards and the board entry, under the reworded bound.
- F14: D2 admits removing an exported helper only deleted tests used.
- F15: the support log puts Turn 2 before Turn 3 and Q12 after Q11. A Round 1 entry under Review rounds names the Turn 3 resolutions this round replaces.

No test was added or changed, so no red-check applies; the round has no gate.

## Self-check

- fix-consistency, MEDIUM, D3 criterion admits no tier1 flow row for the skip cases: fixed (criterion admits rows of the D5 flow D3 names).
- fix-consistency, LOW, Round 1 log entry omits F2: fixed.
- fix-consistency, LOW, D5 creelcli bullet leans on `addHub` against D4's no-hub-builder rig: fixed, merged with fix-proposal's `hubs` finding.
- fix-consistency, LOW, D3 rationale fits only the moves: fixed.
- fix-claims, LOW, the retry cap is not in `inbound.retryOrGiveUp`'s body: fixed (function name dropped, family kept).
- fix-proposal, MEDIUM, `hubs` steps cannot share one second hub or registry: fixed (fresh registry and own hubs per `hubs` step).
- fix-proposal, MEDIUM, F13's bound forbids the tables D1 and D3 ask for: fixed (bound reworded).
- fix-proposal, LOW, skip rows use `t.Setenv` and cannot join a parallel table: fixed (rows run serially).
- fix-proposal, LOW, a file holding only a pure decision does not belong in `unboundedWaitFiles`: fixed (only a new wait or loop file joins).
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
