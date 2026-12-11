# Lens review

Every lens fork returned a report: coverage, row-validity, forced-edits, guard-reach and way-forward.
Duplicate findings are merged onto one line, naming each lens that raised them.

- coverage 4 + forced-edits 4 — MEDIUM — fixed differently: proposed taking the options from the caller or stating the choice; both are done. `Bolt.Squash` takes `opts SyncOptions`, runs no git under SkipGit or SkipPush, and passes the options to its push and pulls. Card 8 passes `EnvSyncOptions()`, and the overview states this.
- way-forward 2 — MEDIUM — fixed as proposed: card 5 step 1 now calls `b.PushRecorded(opts, rec)` on the verb's own record, so the push's replay losses reach `Losses`.
- coverage 1 — MEDIUM — fixed as proposed: card 5 adds a `beforeImport` hook and a Check row. The hook alters the chain before the import; `Squash` returns `BoltSquashFailed` and origin's ref is untouched.
- coverage 2 — MEDIUM — fixed as proposed: card 5 adds an `afterPull` hook and a Diverged row. A local commit made after the pull makes `Squash` return `BoltSquashFailed`, and origin's ref is unchanged.
- coverage 3 + row-validity 5 — MEDIUM/LOW — fixed as proposed:
  - The reference chain is read after the Lease row and covers every commit, the fixture's own included.
  - Expiry also covers every commit origin held after the first squash, bar its baseline.
  - The Days row compares against that reference chain, the Diverged and Lease commits included.
- coverage 7 — LOW — fixed as proposed: the Days row compares committers with their dates as well.
- way-forward 1 — MEDIUM — fixed as proposed: card 5's check-mismatch error and its non-lease refusal error each name a way forward. They render the key through `configengine.KeyName`, so `BoltSquashKey` moved from card 8 to card 5. Card 7's event line already carries the error text.
- way-forward 3 — LOW — fixed as proposed: card 3 deletes the scratch ref on every return path once the stream ran.
- guard-reach 1 — LOW — fixed as proposed: card 3's identity check is now a fail-loud invariant guard with no reaching input and no test.
- guard-reach 2 — LOW — fixed differently: proposed refusing in card 2 or card 5, or bounding the case in card 5's Intent.
  - Card 2's `CheckSquashedChain` now takes `now` and refuses a rebuild whose baseline gets an earlier effective day than its group's last commit had, with a row `ABaselineDatedBeforeItsLastCommitsDayFails`.
  - A bound alone would still push a rewrite no Bolt standing at the folded tip can realign onto (`internal/fabriccore/boltrealign.go` `RealignVerdict`). The refusal pushes nothing, and its error names the way forward.
- guard-reach 3 — LOW — fixed differently: proposed re-checking the pause before step 4 or stating that the check runs once. Card 7 now states that the pause is read once, at the start. Card 5 states that steps 2 to 4 take no pause admission and meet a mid-attempt pause only at the process's pause gate on each network call (`internal/pauserecord/hold.go:466-473`). An admission held across them would let the network calls through while a pause stands.
- forced-edits 1 — LOW — fixed as proposed: card 5 moves `internal/fabricengine/doc.go` from Extends to Edit and rewrites the sentence at doc.go:42 to name `boltsquash.go`'s allowlisted leased push.
- forced-edits 2 — LOW — fixed differently: proposed listing export_test.go's header comment as a target. A `_test.go` path that has symbols is refused under Edit (`edit-test-file`). Card 5's Intent instead names the header-comment change beside the `SetSquashHooks` handle that lives in that file.
- forced-edits 3 — LOW — fixed as proposed: card 4 lists `internal/fabricengine/housekeeping.go` under Edit, with the header-comment change and its closing gc sentence named.
- coverage 5 — LOW — fixed as proposed: the overview's Shared Decisions bullet now states D2's rule and how keeping the prefix in place meets it.
- coverage 6 + row-validity 3 — LOW — fixed as proposed: the row is renamed `ARestCommitWhoseCommitterDiffersFails`.
- row-validity 1 — MEDIUM — fixed differently: proposed a lease refusal at the end of day 1 repeated at day 2's first tick. A lease refusal leaves day 1 open, so the row needs the outcome that ends the day. The row now runs lease refused, lease refused, squashed, then squashed at the next day's first tick, which only the `OutcomeDay` comparison records.
- row-validity 2 — LOW — fixed as proposed: the row is renamed `AFutureDatedCommitHoldsNothingBack`, and the card says `TestEffectiveDays` pins the cap.
- row-validity 4 — LOW — fixed as proposed:
  - Card 1 adds the helper `commitApart`, which sets the author and committer names, emails and dates apart, and uses it in `TestFirstParentReads`.
  - Card 3's row builds commits with their own file content through `commitApart`.
- row-validity 6 — LOW — fixed as proposed: card 7 states that a nil `Enabled` reads as the switch off.
- row-validity 7 — LOW — fixed as proposed: card 8 adds `TestLoadConfig_ReadsTheBoltSquashSwitch` (tier1). It checks that the template default reads false and a seeded `bolt_squash: true` reads true.
