---
round: 1
focus:
  - "Scope against the board entry: the entry asks for a per-test breakdown of rig setup against the run, decisions moved into I/O-free tier0 rows, one rig shared across tests and only a few broad tests kept. The diff instead removes waits and splits flows over more hubs. Settle which asks the diff meets, and check against the code the change description's claim that the decisions were already moved."
  - "The split queued-Finalize flows (finalize_queue_*_test.go): does every phase that moved to a new hub still get the queue, parent and run state it relied on from earlier phases, so that it still exercises what its name says? Check phases that can now pass vacuously, removed calls such as clearQueue, and added setup such as addWorked."
  - "The file headers and doc comments of the split flows: do they describe the phases each flow now holds, including the session fakes and the stated PATTERN-test-stand-ins exceptions?"
  - "The new seams: shortLockPoll with landingshed.ParentLockDeps.Sleep, and runpusher.BoardDoneWrite with boardengine.HubConfig. Does production behaviour stay the same, does any test lose coverage of the real wiring (the parent-push fixture replaces DoneWrite), and does any phase depend on the one-second poll floor for what it asserts? Check also that docs the repository requires for such changes land in the diff."
  - "The change description's measurements and claims of a cut: do the before and after figures support each claim, were they taken on the final commit as the entry asks, and does each figure show that its command reached the changed path?"
  - "The change description's Merge danger section: check the door and the blast radius against everything the diff touches, including the board and runpusher packages."
---
