```yaml
lens: code-correctness
outcome: reported
```

**Lens: code-correctness — each function/branch, the case run, correct or not**

- `Relay.takeOver`, `TakeOver.Dir == ""` → returns nil. Correct.
- `Relay.takeOver`, old tick present, no old `relay.json` → tick removed, returns nil before `ReadTakenOver` is set; the AUTONOMY mailbox is never read. **Wrong** vs D5 (F1).
- `Relay.takeOver`, record with forwards/answerers/waits/offers → entries merged with `TakenOver`, offers handed, old relay.json removed. Correct.
- `Relay.takeOver`, `TakeOverOffers` fails → returns before merge; old record kept; retried next tick; `autonomyengine.TakeOverOffers` keeps existing keys so retry is idempotent. Correct.
- `sendEscalatedHolds`, two owed escalated halts, second `PostTagged` fails → first line already posted; error keeps the old record, so the next tick posts the first line again (F3).
- `sendEscalatedHolds`, orch strand not recorded → error each tick blocks the whole takeover, including taken-over forwards/answerers (F4).
- `sendEscalatedHolds`, escalated halt owing nothing → dropped. Correct.
- `readTakenOverMailbox`, nil `TakenOverCreel` → reads nothing. Correct. First read after takeover with no entries → clears `ReadTakenOver`. Correct. Entries standing → keeps reading. Correct.
- `readMailbox`/`clearFailedReads`/`dropFailedMessage` with `takenOver=true`, read fails twice then succeeds → separate `TakenOver*` lists counted and cleared. Correct. Acked read removes ids from `TakenOverSent`. Correct.
- `handleMessage` takenOver, post with no run from a non-run sender → dropped and logged. Correct. A run's question → `forwardPost` with takenOver; answered via `holder(true)`. Correct.
- `markHeld`, own and taken-over ids → each marked by its holder; one failing still tries the other; errors joined. Correct.
- `relay`/`settleOriginal`/`settleDroppedReply`/`relayAnswer`/`settleAnswerer` → each uses `holder(entry.TakenOver)`. `originalStateOf` reads the log via the relay's own client (assumes log reads aren't holder-restricted). Correct as far as visible.
- `holdOperatorHalt`, operator-step halt, `RunState` errors (or found=false) on first notice → `step=""`, `NoteOwed=false`, hold reason names the halt alone; halt key now recorded so a later notice returns early, and `retryHeld` never pays a note → the user note is lost for good. **Wrong** (F2).
- `holdOperatorHalt`, step named, `Hold` fails → `HoldOwed` stays, note still filed, `retryHeld` retries the hold. Correct.
- `holdOperatorHalt`, hold refused (`ErrRunOwnedElsewhere`) → no note filed. Correct per doc.
- `retryHeld`, NoteOwed with nil Verb → skipped; nil Hold → returns early. Correct.
- `payNote`/`fileUserNote`, no note on board → `lym board get <slug>` prints `{"ok":true,"task":null}` (`internal/boardcli/cli.go:984`, bare slug accepted per its help), then upsert. Correct. Note already stands → no second upsert. Correct. Upsert prints `ok:false` → error returned, note stays owed. Correct.
- `OperatorStepNote("p","Holistic-Fix@1")` → `step-p-holistic-fix-1`. Correct. 40-char slug → cut to 23 chars + `-` + 8 hex ≤ 32. Correct. Empty halt key → `step-p`. Correct.
- `operatorStepWay` → note slug from `stop.reading.Halt.Key`, relay uses the notice's `halt:` stamp; both carry the halt key. Correct.
- `checkRelayWrite`, new user note → admitted; new bug note → refused; edit existing task → refused; relabel existing note to user → refused; unchanged entries skipped; dropped done entry allowed. Correct.
- `isRelaySession("ly:RELAY")`, `("ly:b:RELAY")` → true; `("ly:b:worker")` → false. Correct.
- `runLymVerbAs`, caller set → os/exec keeps last dup env key, `LYM_STRAND_NAME` replaced. Correct. Empty caller → dobby env. Correct.
- `Module.Tick`, level unread or halts → returns nil, no plan read. Correct.
- `offerDrafts`, second tick within a minute → no plan read. Correct. Plan read fails → `plannedAt` already set, retry waits a minute (matches doc). Offered slug with takeover unread key → converted to current key, not offered again. Correct. Pending slug with unread key → keeps Since, takes current key. Correct.
- `offer`, `isDraftTask` fails → nothing mailed, error returned. Correct. A task of a project offer released → that offer dropped, not recorded. Correct. No orch strand → error, offers stay waiting. Correct.
- `pruneForwards` (module, at full) over `.lym/autonomy/forwards` → that dir also holds forward files of taken-over question forwards; one older than a week is removed while its entry stands (F5).
- `dobbyPrograms.tick` → relay then module, errors logged per episode. Correct.
- `relayOfRun`/`RunPostReceiver`/`daemonOptions` → symbol swaps only. Correct.

**Findings**

- **F1 — MEDIUM — design — `internal/relayengine/takeover.go#takeOver` (the `!found` return)** — With no old `relay.json`, `ReadTakenOver` is never set, so a run post already waiting in the `AUTONOMY` mailbox is never read; D5 asks the mailbox be read once at the takeover "even when the taken-over record holds no entry". Evidence: takeover.go `if !found { return nil }` precedes the `updateRecord` that sets `own.ReadTakenOver = true`; mailbox.go `readTakenOverMailbox` early-returns unless `ReadTakenOver || holdsTakenOver()`. Such a post waits on creel's fallback sweep instead of the relay.
- **F2 — MEDIUM — design — `internal/relayengine/held.go#holdOperatorHalt` / `operatorStep`** — A transient `RunState` failure (or not-yet-written status) on the first notice of an operator-step halt records the halt with no step and `NoteOwed=false`; the "taken up once" check then blocks every later notice and `retryHeld` only pays `NoteOwed`, so the user note is never filed and the hold reason never names the step. Evidence: held.go `operatorStep` returns `""` on `err`/`!found`; `halt.NoteOwed = step != "" && m.deps.Verb != nil`; `retryHeld` `noteOwed := halt.NoteOwed && ...`.
- **F3 — LOW — design — `internal/relayengine/takeover.go#sendEscalatedHolds`** — Lines are posted before the record merge and old-record removal; a failure of a later post, of `updateRecord` or of `os.Remove` makes the next tick post the same escalated-round lines to the orch again. Evidence: takeover.go `PostTagged` inside the loop; old record removed only after `updateRecord` succeeds.
- **F4 — LOW — design — `internal/relayengine/takeover.go#sendEscalatedHolds`** — With no orch strand recorded, one owed escalated halt fails the whole takeover each tick: no forward, answerer or wait is moved and `ReadTakenOver` isn't set, so replies to taken-over forwards and taken-over answerers' verdicts go unhandled until an orch strand is recorded. Evidence: takeover.go `if !recorded { return nil, fmt.Errorf(...) }` propagated before `updateRecord`.
- **F5 — LOW — design — `internal/autonomyengine/forward.go#pruneForwards` (called from `Module.Tick`)** — The module prunes every file in `.lym/autonomy/forwards` a week after its last write, including the forward file of a taken-over question whose relay entry still stands; the orch role then treats a missing forward file as needing no action. Evidence: module.go `Tick` → `pruneForwards(m.deps.Paths.ForwardsDir, now)`; relayengine/prune.go comment that the old forwards dir is now the module's; taken-over `relayEntry.Path` points into it.

**Tool calls**
1. grep `internal/boardcli` for `get` output / `set-status` usage — context lacked what `lym board get` prints for a missing slug.
2. Read `internal/boardcli/getoutput.go` + callers of `outputGetTask` — confirm the `task: null` envelope.
3. Read `internal/boardcli/cli.go:940-986` — `get` not-found branch.
4. Read `internal/boardcli/cli.go:880-935` — `get`'s argument parsing (bare slug accepted, as the relay/module pass).

No throwaway repositories created.
