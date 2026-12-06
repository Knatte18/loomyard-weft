```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. I ran the diff's functions against concrete inputs. Four findings below; no throwaway repositories created.

**Per function: case run → verdict**
- `RunPostReceiver` / `moduleOfRun`: empty run, prime run, beam run, parent a run, level `off`, dobby lock free, tick stale or absent, no shortname. → correct. Every read failure falls back to the orch and is logged at Debug.
- `Module.Hand`:
  - question chase for a forwarded id → no item; correct.
  - level `off` → `Direct`; correct.
  - no orch recorded → wraps `ErrNoOrchStrand` with `%w`; correct. `handRunWatchLine` uses `errors.Is`. `knockoff.go:633` uses `errors.Is`. `piecer.go:586` returns the bare sentinel.
- `Module.dispatch`: question → `Ask` plus `addForward`; non-question → `PostTagged`. Run tag wrong when the original carries none (F1).
- `Tick`, `readMailbox`, `handleMessage`:
  - creel notice, reply, already-sent id, new post; correct.
  - one failing message releases the whole read (F2).
- `relay`, `originalStateOf`:
  - settled, moved, gone → reply dropped and entry removed; correct.
  - held → `Reply` then `removeForward`; failure window in F2.
- `settleForwards` / `settleForward` / `settleOriginal`: settled, gone, moved, unanswered forward → correct. Run-gone check wrong on a failed first listing (F3).
- `markHeld`: empty ids → no call; `Sent` plus forwards' originals marked. Correct; journal growth in F4.
- `writeForward`, `quote`, `longestBacktickRun`, `stripStamp`: 0, 3 and 5-backtick bodies, a body with no stamp, a body ending `; autonomy: bogus` → correct.
- `QuestionChaseID`: question chase, driver chase, notice line → correct.
- `isOpenQuestion`, `SettleUnanswered`, `MarkHeld`, `fallBackLocked`, `applyFellBack`:
  - correct for a program-held question with a fallback.
  - `sweepSubjects` (`sweep.go:200`) now includes the asker of a program-held question, so an asker-gone settle still covers it.
  - `applyFellBack` resets `Marked` and status.
- `orchcli.postNotice` / `PostAsProgram`: routed receiver and `Fallback` are applied once through the `resolved` closure. Correct. Not verified: whether `notifyPrime` used to wrap an `orch()` error with the line; `postNotice` now returns it bare.
- `creelcli.parentReceiver`: no strand env → `location.WorktreeName` as run. Correct. It sets no `Run` on the request (F1).

**Findings**

1. **MEDIUM, design, `internal/autonomyengine/module.go:725`.**
   - The forward carries `tags.Run = item.Tags.Run`.
   - A post from `lym creel post --parent` never sets a Run: the `Request` in `internal/creelcli/cli.go` carries only `Fallback`, so `message.Run` is empty.
   - Only the slug is derived, via `TaskSlug(from)` in `forwardPost`.
   - So the forward's `PostTags.Run` is empty for run posts and questions from strands.
   - D4 requires the original's run tag so a pair's teardown drops unread forwards (`DropRun`).
   - Fix: in `dispatch`, set `tags.Run = item.Slug` whenever it is non-empty, not only when `item.ID == 0`.
   - Add a row in `module_test.go` asserting the forward's journal Run tag.

2. **MEDIUM, design, `internal/autonomyengine/mailbox.go:488` and `relay.go:604`.**
   - A single message whose handling keeps failing blocks the whole mailbox.
   - `handleMessage` returns an error, `ReadAll` releases, and every later message is re-read each tick.
   - `readErr != nil` also stops `WriteTick`, so the module reads stale and its runs fall back to the orch.
   - Poison cases:
     - `Creel.Reply` refused. This can happen when the answer plus the instruction exceeds creel's one-line delivery limit. Not verified whether the limit applies to program replies.
     - A crash after `Reply` but before `removeForward`: the redelivered reply sees a "held" original and the second `Reply` is refused.
   - Fix: in `relay`, when `Reply` fails with a daemon refusal (`creelengine.IsDaemonRefusal`, used in `server_test.go`), log, `m.record`, call `removeForward`, and return nil.
   - Keep returning other errors, which are transient.
   - Add a tier0 row with a refused reply.

3. **MEDIUM, design, `internal/beamcli/dobbyautonomy.go:82` (`lastListedRunSlugs`).**
   - `last` starts nil, so when the first listing fails it returns nil.
   - `settleForward` reads `!slices.Contains(m.deps.Runs(), entry.Run)` as "run gone" and settles every open forwarded question unanswered.
   - The comment says an empty listing must not read as gone, but the initial state does.
   - Fix: change `Deps.Runs` to `func() (slugs []string, known bool)`. Return `known=false` until a listing has succeeded, and have `settleForward` skip the run check when `known` is false.

4. **LOW, design, `internal/creelengine/fallback.go:326` (called from `markHeld` in `mailbox.go:577`).**
   - `MarkHeld` appends one journal record per held id per module tick.
   - A question open for hours therefore adds a record every tick.
   - Fix: have the store skip the append when the message's last mark is younger than a fraction of `fallbackAfter`, or mark only ids whose last mark is older than that.

**Tool calls**
1. `grep` for `isOpenQuestion(` and `ErrNoOrchStrand` outside tests: the manifest did not show the other callers or how the sentinel is compared.
2. Read `internal/creelengine/sweep.go` lines 120–249: to see how `sweepSubjects` and `releaseGoneHolder` treat program-held open questions, which the diff does not show.
