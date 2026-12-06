```yaml
lens: way-forward
outcome: reported
```

Way-forward lens on the plan's refusal, stop and recovery ends.

1. MEDIUM — Card 9, the relay record and `Tick` step 3. Some relay entries can never be cleared, and their originals are marked forever.
   - Case a: the orch replies to a forward, but `relay`'s `Reply` fails for a reason other than "original settled or asker gone". Card 9 drops the entry only for those two reasons. The forward stays answered, so step 2 never fires. Step 3 then marks the original on every tick, so creel's fallback sweep never moves it. The asker's turn end stays held with no next step.
   - Case b: the original fell back to its orch strand (card 4). After that, `Reply` and `SettleUnanswered` on it are refused because the module no longer holds it (`creelengine#Store.ReplyWith` requires `original.Holder == sender`). Card 9 names neither refusal as a reason to drop the entry. The entry stays for good, which breaks D4's "does not grow without bound". `Hand` also keeps swallowing that question's `[dobby chase]` lines, because `QuestionChaseID` still finds it in the record.
   - Fix: drop or retry-bound any entry whose original the module no longer holds or whose relay failed, and treat a held-elsewhere refusal like the settled case.
2. MEDIUM — Card 9 `Tick` step 1, the outcome of a failed mailbox item. Card 9 never says the `ReadAll` handler returns the dispatch error.
   - `creelcli#GoClient.ReadAll` acknowledges only when the handler returns nil. If a failed dispatch (no orch strand, file write failure) still returns nil, the item is read and lost.
   - Card 4 makes a read plain post "no candidate", so the fallback sweep never recovers it. Step 3 marks only relay-record originals, so a lost question is not recovered either.
   - If the handler does return an error, every message in the batch stays unread, including ones already dispatched. The next tick then forwards them again.
   - Fix: state the per-item outcome, for example return the error so the post stays unread and becomes a fallback candidate, and say how a partly dispatched batch avoids duplicate forwards.
3. MEDIUM — Card 9 `Tick` step 1, a mailbox item with no `Fallback`. Step 1 dispatches a mailbox item "to the orch strand its `Fallback` names", and an empty `Fallback` gives it nowhere to go.
   - Card 3 stores a `Fallback` only for rerouted posts. A strand can also post straight to `<shortname>:AUTONOMY`, and so can a post whose fallback creel dropped.
   - Card 4's sweep skips posts with no `Fallback`, so nothing moves such a post on. It either sits unread forever or is lost, depending on finding 2.
   - Fix: name a next step, such as resolving the item's orch through `Deps.Orch`, or settling or returning the post with a log line.
4. MEDIUM — Card 10, the `RunWatch.Post` wrapping. At `lym`, `Hand` returns `dobbyengine.ErrNoOrchStrand` as an error when no orch strand is recorded.
   - Today that case reaches the run watch as `posted=false, err=nil`: it breaks and keeps the line owed with no attempt counted (`internal/dobbyengine/runwatch.go:316-331`).
   - Returned as an error, it counts toward `watchPostMaxAttempts` and the line is dropped. A run watch with no orch strand now loses its lines instead of waiting.
   - Card 10 does not map `ErrNoOrchStrand` to `(false, nil)` in the closure. Fix: add that mapping.
5. MEDIUM — Card 10, the triage recovery path. Today `hubTriageDeps`' `Post` fails while the dobby worktree's own orch is not live, so the notes stay fresh for a later tick (`internal/dobbyengine/triage.go:351-356`, and the comment on `internal/beamcli#hubTriageDeps`).
   - At `lym`, `Hand` dispatches through `Deps.Orch`, which card 10 sets to `orchroute.From(worktree, orchcli.OrchLive)`. That walk keeps the line at a stopped orch while reed holds its strand, or passes it up to an ancestor orch, and it never checks the own orch's liveness.
   - So the triage line is accepted, the notes are recorded as seen, and the "later tick" retry no longer happens. The line goes to an orch the current wiring deliberately avoids.
   - Fix: keep the own-orch liveness gate and the no-walk receiver for triage items. For example, resolve the triage orch with `NotifyOrchAt`'s rule and fail while it is not live.
6. LOW — Card 3, `Store.SettleUnanswered`'s refusals. The card lists four refusals but names a way forward for two: a strand caller (answer with `lym creel post --reply`) and a message that is no open question (a settled question needs nothing).
   - The refusal for an id that names no message, and the one for a message the sender does not hold, name no next step.
   - The not-held refusal is exactly the one the module meets after a fallback move (finding 1).
7. LOW — Card 4, the fallback of a forwarded question. Moving the original to the orch strand leaves the module's forward of that question standing at the same orch, still chased.
   - The orch then holds two open asks for one question.
   - Nothing settles or withdraws the forward when the original moves, so the forward's chase and settle run on after the original already reached the orch.
8. LOW — Card 9 `Hand`, a dispatch that fails after the file is written. `Hand` writes the forward file, then mails. A failed mail returns an error, and the seam retries on the next probe.
   - Each retry writes a new file, with a time-ordered name.
   - Nothing removes the files an earlier attempt left, and no card bounds the forwards directory.

Tool calls:
- Read `internal/dobbyengine/runwatch.go:300-335` and `internal/dobbyengine/triage.go:340-365`, to see how each caller treats a post error against `posted=false`, which my context did not show.
