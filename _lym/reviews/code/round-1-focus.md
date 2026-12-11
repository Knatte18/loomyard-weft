---
round: 1
focus:
  - "internal/kwinplace/homeread.go (planMovedHomes, sessionWindow, RecordMovedHomes): is the window found through the session's terminal clients always the window the places entry describes? The write checks the entry against the pid read from the places file, not against the found window. Trace a reattach from another terminal, several clients on one session, and a terminal process with several windows, and compare with how a placement finds a parent orch's window and with what retile later reads from the entry."
  - "internal/kwinplace/homeread.go against the places-file and placement code it reuses (rehome, homeOf, Settled, lockPlacements, writePlaces): does a rehome here leave Home, HomeName, HomeNumber, OrderKey, LastDesktop and Output as a placement would, including for an entry with no home or a home that is no longer a desktop, for a task window that counts from its parent orch's desktop, and under the existing way a hand move takes a new home once another window is placed? Does Settled cover every case where a placement still runs?"
  - "internal/reedcli/homeread.go and primeTick in internal/beamcli/dobbyprime.go: what happens to the goroutine and its placement lock when the dobby stops, re-execs or hibernates mid-read, and how long is the lock held while tmux is asked once per remembered worktree and KWin is queried? Can this delay or fail a placement or retile?"
  - "The first tick reads at once and every few minutes after: what does the read do on a prime without KWin, a tiling screen or a session bus, or with window placement off for the whole hub (log noise, KWin scripts still run)? Does any existing test that calls the prime dobby's Tick now reach the real KWin, D-Bus or tmux from a goroutine?"
  - "Tests: internal/kwinplace/homeread_test.go covers the Flow read; check whether each skip case fails for the reason its name states, and whether the new timer behaviour of WindowHomeReader.Tick (interval, never two reads at once) and the write-time guard on a newer or unsettled entry are covered by any test."
  - "Prose that states when a home is recorded: the new text in internal/kwinplace/doc.go, internal/reedcli/doc.go, internal/beamcli/doc.go and the retile help in internal/reedcli/retile.go, plus any unchanged doc comment, help text or docs page that still says a home is recorded only when lym places a window. Do they all agree with the code and with each other?"
---

Seed pass: no round has been judged.
The answer key is the decision record's Goal section; its other sections are empty and the run has no plan.
The entries point at where the new read meets existing placement state, the dobby's lifecycle, test coverage and prose.
