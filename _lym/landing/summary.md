# Report the live trial of kwinplace's session-bus back channel

Adds `docs/research/kwinplace-no-use-followup-7ae50c.md` and its index entry.
No code changes.

The session-bus back channel (`b650d953c`) landed without a live run.
`TestContract_TheRealKWinAnswersAsRecorded` has since run once on neve, a Plasma 6 Wayland desktop, and passed.
The test fails every `journalctl` call of its query script run,
so the report it checks can only have arrived through KWin's `callDBus` to `org.loomyard.KWinPlace.Report`.

## Design decisions

- The second planned trial, a retile on the domain-user machine of issue #445, was not run.
  It is deferred to the user note `kwinplace-retile-trial`, since it needs a machine that was not at hand.
  Nothing here shows that the channel works for a user whose KWin script markers go to the system journal.
- The report's `commit` field is `unknown`, because the head of the checkout the test ran in was not recorded.

## To check by hand

- The `outcome` in the report's preamble and in its entry in `docs/research/README.md`
  must state what was done because of the study, not the trial's result.
  Both now read that nothing has acted on it yet and name where the retile trial is deferred.
- The retile trial on the domain-user machine.

## Merge danger

**Door:** two-way
**Blast radius:** docs
