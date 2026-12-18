---
round: 1
focus:
  - "internal/loomcli/landingparentlock.go ConsumePause, with internal/landingshed/parentguard.go and the shedengine persist of the halting Stuck: does the cleared pause_after stay cleared on every path from the fire to the next entry of the row (a failed or cancelled halt persist, a step that dies in between, a pause recorded or moved between the unlocked read and the update), and what does the operator's pause lose on each?"
  - "Pause semantics after the fire: `pause --after <row>` also means stop once the row is done. Settle whether clearing it mid-wait, so a resume runs past the row without pausing, matches the record's Goal and the change's own claim that it mirrors how a fired --before/--after clears conditions at a row boundary (compare which fields each clears, and the state each leaves)."
  - "The new halt note's way forward: does `lym loom resume` alone re-run the lock-taking row from this blocked halt at every row the guard serves (Publish, Finalize, the parent-merge rows), including the case where the holder name is not a slug or the holder changes? Check the tests exercise halt then resume, not only the seam and the message text."
  - "Outside-writer ownership of pause_after: internal/shedengine/status.go's Status field-ownership comment, internal/shedengine/run.go and sheddriver's relaunch admission describe who writes and clears pause conditions; check each still holds now that loomcli clears pause_after and pause_after_by."
  - "Scope: search for other text or callers that still say a fired pause during the lock wait stays recorded or needs `lym loom goto` to clear it (command help, package docs, docs/, orch or driver stencils), and for any other pause-ended wait with the same re-halt loop."
  - "The landingdeps.go split into landingparentlock.go and the lowered file-length ratchet: is the move verbatim apart from the behaviour change, and do the file headers, doc comments and commit messages still describe what each file and commit does?"
---
Seeded from the diff and the decision record, which holds only the imported Goal.
No round has been judged; these are places to look, not findings.
