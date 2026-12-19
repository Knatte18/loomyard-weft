```yaml
lens: guard-reach
outcome: reported
```

Task: guard-reach review of the plan's cards, checking whether each guard, refusal or branch the cards add or move can be reached.

**Finding 1, BLOCKING (card 11, `HostRoutes`).** The predicate as written drops the "no routes installed" refusal, so a tented write would commit locally instead of refusing.
- Card 11 makes the host-or-local routing one bool: inside a tent, with the worktree set, the path the own records worktree or the Bolt directory, "and routes installed".
- In today's code a tent's own path with no routes installed is an error. `internal/fabricengine#installedRoutes` returns "this process installed no routes to the host … way forward: run the verb through the lym binary". Both `internal/fabricengine#ownRecordsRoute` and `internal/fabricengine#tentBoardRoute` return that error, and neither falls back to local.
- With `routes installed` as an input of `HostRoutes`, that state answers false. `commitRecordsPathsHeld` and `commitBoardPaths` then take the local `StageAndCommit` from inside the tent.
- Fix: keep `installedRoutes`' error outside the predicate. The routing answer should cover only tent, worktree and path; the engine still refuses when routes are missing.

**Finding 2, MEDIUM (card 13, `AnchorOwnerRefusal`).** Splitting the checks between core and CLI changes which refusal fires first unless the card stages the core answer around the reed check.
- Today the order in `internal/fabriccli#refuseAnchorChange` (anchor.go:214-250) is: move record and foreign owner, then reed, then driver lock, then batten, then unfinished runs (`refuseUnfinishedRun`), then dobbies.
- Card 13 puts the driver lock and the unfinished runs in the core and keeps reed and batten in the CLI, asking the core "with the rest".
- The driver-lock check sits between the reed and batten checks. Asked once, the core either answers before the reed read or after the batten read. A worktree with reed held and the driver lock held would then refuse with the driver-lock words instead of the reed words.
- Fix: state the staged facts, so the core answers which read is due next and keeps today's order, or keep the driver-lock check inline.

**Finding 3, MEDIUM (card 22, step 2).** The kept standing-fake rows of `TestChangeAnchor` may become unreachable.
- Card 22 has `anchorFake.deps` fill the removed seams (`ForeignOwner`, `MoveRecord`, `DriverLockHeld`, `RunUnfinished` and the rest) "from the real readers over a temporary directory".
- `refuseAnchorChange` reads `MoveRecord` and `ForeignOwner` first and returns any error before `ReedHeld` (anchor.go:220-227).
- The real `internal/fabriccli#foreignOwner` (anchordeps.go:401-421) calls `machinename.ReadIdentity` and `boardengine.ReadOwners(boardDir)`. Over a temporary directory with no board, the second read cannot answer "no owner" as the fake did. I did not confirm that it errors there.
- If it errors, the kept reed, hub-reed, gate, hibernation, dobby and relay rows (anchor_test.go:150-257) never reach their refusals.
- Fix: say what state the readers need to answer "none", or keep those seams' benign answers for the kept rows only, as D4 allows for a stand-in a kept test builds on.

**Finding 4, MEDIUM (card 16, `TestTeardown_EndedPairFlow`).** The claim step cannot reach the state the card says it asserts.
- Card 16 says the flow reaches "the skip, busy and claim refusals … each leaving the pair standing".
- No claim refusal exists that leaves a pair standing. In `internal/pairteardown#Teardown.RemovePair`, `settleBoardClaim` runs after the removal. Its outcome is a status write or a warning, not a refusal.
- In `internal/pairteardown#Teardown.driverChecksSkipped`, a claim of `done` makes teardown skip the driver checks, so it never refuses there either.
- Fix: the claim step asserts the claim's settled status after the removal, not a standing pair.

Calls I made beyond my context:
- Read `internal/fabriccli/anchor.go:212-251`, `internal/fabriccli/anchordeps.go:398-421` and `internal/fabricengine/tentrecords.go:50-160`. My context had only summaries of the refusal order, the owner reader and the routes error.
- Read `internal/fabriccli/anchor_test.go:150-257` and `internal/fabricengine/codeworktrees.go:16-46`. My context lacked how the kept rows are wired and how the skip reads are staged.
