---
round: 1
focus:
  - "internal/reedcli/detach.go and internal/reedengine/attach.go DetachClients: D6 says a multiplexer lacking detach-client logs a warning and `lym reed detach` does nothing there, while the code returns the failed call's error and the verb's help says it reports the failure. Settle whether the code, the help and D6 agree."
  - "internal/battenshed/landfriction.go handOffFriction with acquirePolled: does the 10-minute bound, the pause check and the cancel check behave as D2 asks (a pause pauses the row and the resume runs the hand-off again, a spent bound only warns, nothing stands the row Stuck)? Also: is a nil Enabled with a non-nil Copy guarded, and is the mark read and written under the lock in the right order for a crash resume?"
  - "internal/battenshed/land.go Call: the hand-off now runs before acquireLandLock and returns through p.pause on a pause. Does the pausedReason wording and the pause path fit a pause that happened outside the land lock, and does every existing Land test still check what it says now that the friction seams are wired (envkit, wiring_seams tests)?"
  - "Scope of the new Close-Window row: cancel.go childReachedParent and pairteardown runread.go were updated. Grep every other place that enumerates batten rows or matches NameLand/NameRunShed (stage numbering, status/report readers, the dobby, battenAtLanding, overview stage cell) and settle whether one was missed."
  - "internal/battencli/window.go (moved from arm.go): confirm the move changed no behaviour beyond windowClosed, and that reopen_window_test.go covers every acceptance case of the predicate, including a goto back to Run-Shed whose history holds Close-Window."
  - "internal/battenshed/landfriction_test.go and internal/friction/copy_test.go against the acceptance criteria: notes alone land (archive sibling and report skipped), task notes stay, a resume copies only notes the mark lacks, a failed copy warns and leaves the row Done, leftover temp names are removed. Check each test asserts what its name and comment claim."
  - "internal/termwindow/termwindow.go and attach_integration_test.go: the reworded claim that a detached client and a client of a killed session both exit 0 — does the tmux-tier test record both, as D6 requires?"
  - "pattern/PATTERN-run-records.md and pattern/PATTERN-lym-files.md: do the edits make the rewording the Constraints section names (no note deleted before a reflection covers it; internal/friction as the writer of the hub copies; the hub friction directory listed as a cache), without stating more than this part delivers?"
  - "Docs and help (battenshed/doc.go, `lym batten run` help in cli.go, docs/overview.md, `lym reed detach` help): each must describe Close-Window, Land's hand-off and why no Close-IDE row exists, and the detach help must state it ends no process and detaches the operator's terminals. Check the wording is accurate to the code (e.g. 'pair's' vs 'task's' loom.friction.model, the hub directory's location)."
---

Seed rationale: the diff spans a new copy function, a new Land pre-step with a bounded polled lock,
a new recipe row with a window-closed predicate, and a new reed verb. The focus entries target the
places where the code and decision record D2/D6 could diverge (the missing-detach-client behaviour,
the pause/bound semantics of the friction lock wait), the row-enumeration call sites a new recipe row
tends to miss, and whether the tests and docs that the acceptance criteria name match the code.
