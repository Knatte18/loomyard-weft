# Report the live trial of kwinplace's session-bus back channel

Adds `docs/research/kwinplace-no-use-followup-7ae50c.md` and its index entry. No code changes.

The session-bus back channel (`b650d953c`) landed without a live run.
`TestContract_TheRealKWinAnswersAsRecorded` has now been run once on neve, a Plasma 6 Wayland desktop, and passed (1 passed, 0 failed, 0 skipped).
The test fails every journal read of its query script run, so the report it checks arrived through KWin's `callDBus` to `org.loomyard.KWinPlace.Report`.

## Design decisions

- The second trial, a retile on the domain-user machine of issue #445, is left out and deferred to a separate trial, `kwinplace-retile-trial`.
  This is a correction that the written requirements do not yet hold.
  The channel therefore remains unproven for a user whose KWin markers go to the system journal.
- The report's `commit` field is the tip of `main` at the time of the run, since the checkout's own head was not recorded.

## Merge danger

**Door:** two-way
**Blast radius:** docs
