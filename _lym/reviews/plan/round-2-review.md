---
verdict: BLOCKING
findings:
  - id: F21
    severity: BLOCKING
    class: design
    location: _lym/plan/08-add-flow.md:153
    summary: "The error-keeping rule the round-1 fix added carries action errors only, so a failed read or a stop has no way out: card 8 now has AddVerdict return only stop kinds and the result and states no rollback for a failed FieldAddOriginRecord read, and card 11 (line 88) hands ActionHubTeardown a nil cause for a stop or failed read after the hub's creation"
    fix: "In card 8, say AddVerdict returns the stop kinds, the result, and unchanged every error value a read kept in the facts (as `fabriccore.PullFacts.OpeningErr` holds an `error`): parent, status, anchor, probe and judge errors keep their type and wrapping, which `internal/fabriccli/fabric.go` relies on with `errors.As` for `*ErrRemoteLeftover`. Say also that a failed FieldAddOriginRecord read is kept in the facts and not returned to `runRule` (executor.go:138-141 would return with no rollback and no regeneration), that AddRule answers AddRollback for it as for a failed action after the code worktree's add, and that runAdd returns `read adopted origin record: %w` as add.go:729-731 does; add the TestAddFlow and TestAddRollback rows. In card 11, say the teardown's cause is also the error of a failed read, and of a stop, after the hub's creation (refuseUncheckedOutWarpClone, checkedOutBranch, readJoinedBoardRecords, the one-repository binding resolution with `errors.Is` still matching ErrWarpBindingMismatch, the stale marker, the subpath that is no directory, the prime resolve), so `teardownHub` never gets nil: with nil it returns nil on success and formats `%!w(<nil>)` on failure (clone.go:1319-1322). Add a TestCloneFlow row for a failed read after the hub's creation."
  - id: F22
    severity: BLOCKING
    class: design
    location: _lym/plan/02-workspace-builder-seam.md:142
    summary: "Card 2 again enumerates the ideengine checks by hand and misses two that read a workspace file: checkTaskSlugOpensBareFolder (spawn_hub_integration_test.go:283, 346) and checkBeamWithoutReadableOriginOpensBareFolder (line 497); with no builder installed nothing can write the file, so their unchanged-file and no-beam-file assertions pass vacuously, against D13's rule that such tests install the builder"
    fix: "Add `internal/ideengine#checkTaskSlugOpensBareFolder` and `internal/ideengine#checkBeamWithoutReadableOriginOpensBareFolder` to card 2's Edit list (checked with `lym loom validate-plan --overlay`, which reports no blocking finding), have each install `&Workspace` as the other checks do, and replace the hand count with the search that finds them: `grep -n 'HubWorkspacePath\\|BeamWorkspacePath' internal/ideengine/*_test.go`, every check it hits installing the builder (resetPrimeEditorState only removes the file). Unverified: that checkTaskSlugOpensBareFolder fails once a task seed or spawn regenerates the file, and the beam check once an unreadable record is treated as a beam."
  - id: F23
    severity: BLOCKING
    class: design
    location: _lym/plan/03-fabric-test-imports.md:71
    summary: "Card 3 turns fakeWorktreeSeam, a hand-written stand-in for heddle's render that refuses on command, into a new testkit kit type and installs it in a new fabriccli test; PATTERN-test-stand-ins forbids adding a stand-in for a repository module, PATTERN-test-isolation forbids a kit holding one, and docs/research/no-fake-other-modules/fabric-batten.md gives this fake the verdict `real` (heddleengine.Seam inside a recording wrapper)"
    fix: "Make the kit's WorktreeSeamRecorder a recording wrapper only: it takes an inner seam (the two methods Made and TookIn over fabriclayout.WorktreeEvent), records each event with its checks and made-event hook, passes the call on and returns the inner answer, and has no refusal of its own. The new fabriccli test passes it the real `heddleengine.Seam{}`, as cmd/lym installs, and provokes refusals through heddle's state; fabriccli's test package can import heddleengine, whose dependencies hold no fabriccli. internal/fabricengine's tests, which D12 bars from importing heddle, keep their standing fake, cut down to the refusal, as the wrapper's inner seam: move `internal/fabricengine_test#fakeWorktreeSeam`, `#fakeWorktreeSeam.hear` and `#fakeWorktreeSeam.failWithin` from Delete to Edit (checked with `lym loom validate-plan --overlay`, which reports no blocking finding). Unverified: which heddle state makes Seam.Made and Seam.TookIn fail; TookIn renders only for a changed re-render path, so the pull row's origin commit of `moved.txt` would provoke none. Unverified too that the moved assertions still fail once the code they cover is broken."
  - id: F24
    severity: BLOCKING
    class: decision
    location: _lym/plan/02-workspace-builder-seam.md:119
    summary: "installEchoWorkspaceBuilder and the failing Build and Check builders are hand-written implementations, inside fabricengine's tests, of a seam internal/ideengine fills in production, which PATTERN-test-stand-ins names a stand-in and PATTERN-test-isolation forbids under the package whose seam it is; D13 lets a fabric test set this builder and D12 bars it from importing ideengine, so the card cannot meet all three as written"
    fix: "Name which holds. Either the run's parent records, as an added entry in the decision record, that a fabricengine test may install a builder that only echoes fabric's own request, or fails, to test fabric's own write and failure handling, and that this is an exception to PATTERN-test-stand-ins (with the PATTERN background saying so in card 2's Edit list); the card then cites that entry. Or card 2 moves every assertion on a written, removed or recorded workspace file, and on a failing builder, to internal/ideengine tests that drive the real `ideengine.Workspace` and provoke failures through the settings files it reads, leaving fabric's tests HubWorkspaceFilesForTest and the nil-builder case. The record is needed because the pattern's text and the approved decisions disagree."
  - id: F25
    severity: MEDIUM
    class: design
    carries: F6
    location: _lym/plan/02-workspace-builder-seam.md:115
    summary: "TestAnchorChange's subtest still asks HubWorkspaceFilesForTest, although it asserts what the anchor-change verb wrote (anchorchange_integration_test.go:237 reads the file after completeAnchorChange); recomputing the layout passes even when the verb never regenerates, and no other test asserts that an anchor change regenerates (anchorchange.go:540)"
    fix: "In card 2, remove this subtest from the sentence that routes it to HubWorkspaceFilesForTest and keep it reading the file the verb wrote, under whichever builder F24's decision leaves. With the echo builder that means the subtest and TestAnchorChange's top level drop t.Parallel under D13's sequential rule, the subtest takes its hub copy and then installs, and runs before the parallel siblings resume. Unverified: that the assertion fails once Finish stops regenerating."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: open
    answer: "The remove and hook subtests read the written file again, but TestAnchorChange's subtest, which also asserts a verb's write, is still routed to HubWorkspaceFilesForTest."
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: "Settled by the added entry 'Added after Discussion (parent, 2026-11-30): Prime settings failure keeps its order and text', which card 2 carries."
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
---

### [BLOCKING] Failed reads and stops have no way out of the add and clone flows

**Location:** `_lym/plan/08-add-flow.md:153`, `_lym/plan/11-clone-flow.md:88`
**Issue:** `addSteps` and `cloneSteps` keep the error of a failed action (and clone of a refusal).
Card 8's rewritten `AddVerdict` sentence returns "only the stop kinds and the result",
while the card's facts paragraph still keeps each read's error for the verdict to return.
The origin-record read runs after both worktrees exist, and today its failure rolls the add back (`add.go:729-731`); card 8 keys the rollback on failed actions only.
In card 11, a post-creation stop or failed read reaches `teardownHub` with no cause.

### [BLOCKING] Two ideengine checks lose their workspace assertions

**Location:** `_lym/plan/02-workspace-builder-seam.md:142`
**Issue:** The card names the checks "that read the file" and omits two that do.
Both assert that nothing wrote a file, which holds trivially with no builder.
This is the same kind of miss as round 1's F4, so the fix replaces the list with a search.

### [BLOCKING] A new kit stand-in for heddle's worktree seam

**Location:** `_lym/plan/03-fabric-test-imports.md:71`
**Issue:** Moving the fake into `internal/testkit/fabrickit` and using it from `internal/fabriccli` adds the stand-in the pattern bars,
in a package whose tests can drive the real seam.
The kit's own `doc.go` says it stands in for no other module's data.

### [BLOCKING] The echo and failing builders against PATTERN-test-stand-ins

**Location:** `_lym/plan/02-workspace-builder-seam.md:119`
**Issue:** The card argues from D12 and D13 that echoing fabric's request is no other module's output.
The pattern judges the implementation too: a function in a seam field that another module fills in production is a stand-in, and no change may add one.
The pattern and the approved decisions disagree here, so the parent has to rule or the tests have to move.

### [MEDIUM] The anchor-change subtest no longer checks that the verb regenerated

**Location:** `_lym/plan/02-workspace-builder-seam.md:115`
**Issue:** Carried from F6.
The subtest is classed as one that checks no write, but it reads the file the anchor change wrote.

## Rejected

Focus entries judged as no defect:

- Card 8's hook fires after the code worktree exists, AddRule rolls back on it, `AddFailedByTheHookStillRegenerates` still holds, and the stop order matches `add.go`'s `probes.Wait` block.
- Card 2 keeps the order and text of an unreadable prime settings failure relative to the hub workspace lock.
- Cards 6 and 7: no refusal fires on a fact not yet read.
- The caller searches of cards 4, 5 and 6 cover their targets, and card 3's import search covers every above-fabric import of `internal/fabricengine`'s tests.
- Card 12: the binary starts no detached child on a hub with no pair.
- The overview's "Files with no decision to move" holds.

Seen and not raised, because each sits on text the round-1 fixes did not change and an incremental round takes no new finding there.
Several are real defects, and the first one fails a gate:

- Card 2, `leaveLymsIgnoredFiles` (card line 94): the helper also serves `TestCloneOneURL_JoinsTheNamespacedHub`'s `IgnoredFilesBesideTheOnesLymWrites` row, which wants `.vscode/launch.json, secret.env`. With no builder in `Written`, git's `.vscode/` entry is not expanded, so the refusal names `.vscode/` and the row fails. The test is not in card 2's Edit list.
- Card 2: the deleted splice subtest's fallback for unreadable beam settings (`hubworkspace_integration_test.go:491-502`) has no `TestBuildWorkspaceFile` row.
- Card 2, line 121: installing the echo builder before the subtests copy their hubs goes against `PATTERN-test-isolation` ("takes its copies before installing it") and D13's "builds it first".
- Card 3: the moved pull subtest also asserts `Fabric.Pull` and `PullHub` behaviour, which D12 keeps in fabric, and needs `newOriginHub` and its template, which only `internal/fabricengine`'s tests hold.
- Card 5: deleting `unwire_exclude_integration_test.go` drops the only case where a sibling's plain directory lets the exclude line go. `TestReconcile_ScratchLink`'s `Leaves_` rows, kept whole, repeat the leave rules the new tier0 rows hold.
- Card 7, line 44: `EmptyForkPointMarker` and the two `MoveRecordOnForkPoint` rows are not parent rows, and cutting them drops add's reads of the fork point's marker and move record.
- Card 8: trimming `TestAdd_AdoptOnly` to two refusal subtests drops the only test of `*ErrRecordsWorktreeNotPair` and one of the two held-branch reads.
- Card 8: `FieldAddProbes` can run `judgeWarpLeftover`'s ancestor check on paths where today's earlier probe stops come first (D2).
- Card 9: a failed code switch has no stated answer, and the overview's rule that a failed action gets its inverse would add switches `checkout.go:91-96` never runs.
- Card 9's "Unverified" has an answer: only `checkout_anchor_integration_test.go`'s two subtests reach the marker and move-record stops through `Checkout`.
- Card 9 deletes no test while adding a flow table, against the parent's entry that each part cuts fabric test code.
- Card 10: `ResolveShortname`, `AdoptRecordedAnchor` and `SubpathBeforeReset` return `*Refusal` for texts that hold no `; ` split, two naming no way forward, against the overview's "Stops that name no way forward". `CloneArgs` carries no name for the `--discard-work` flag. `hubWorkWayForward` changes a parameter type and carries no re-sign arrow.
- Card 11: `FieldCloneHub` reads completeness and the hub's work together, so a whole hub, or a `--reset`, starts git processes today's code does not, an `ls-remote` among them (D2).
