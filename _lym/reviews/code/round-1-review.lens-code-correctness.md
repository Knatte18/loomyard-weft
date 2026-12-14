```yaml
lens: code-correctness
outcome: reported
```

Lens: code-correctness. Every function and branch the diff adds or changes, run on a concrete input:

- `refuseTentedMail`, receiver `ly:orch` on hub `ly`, sender tented: `Parse` gives `ly` and role `orch`, so it returns nil and the mail passes. Correct.
- `refuseTentedMail`, receiver `ly:orch-2`: `MatchesRole("orch-2","orch")` is true, so the mail passes. Correct. Reed numbers a second session of a role this way (`orchcli/start.go:38` names the strand by the role), so `orch-2` is a second orch session.
- `refuseTentedMail`, receiver `ly:&lt;beam&gt;:orch`: parses with a slug and passes. This matches the goal's "an orch of its own hub". If the beam orch is tented, `judgeReceiver` would have let it through anyway, so nothing is lost.
- `refuseTentedMail`, receiver `zz:orch` from another hub: the shortname differs, so it falls through to `refuseTentedReceiver`, as before. In `post`, another hub's mail leaves for `postOtherHub` before `checkLocalSend` (`verbs.go:181-183`). Unchanged and correct.
- `refuseTentedMail`, receiver `""` (the reply `receiver` that `relayReplyCheck` leaves empty for mail from another hub or machine): `Parse("")` fails and the old path runs; `judgeReceiver` returns not-a-strand, so nil, as before. Correct.
- `refuseTentedMail`, receiver `ly:BATTEN` (a program): `isOrchName` is false and the old path runs. Correct.
- `refuseTentedMail`, receiver `ly:alpha:driver`, untented: the old path runs and refuses with the relaunch way forward. Correct.
- `refuseTentedMail` when `readStrands` fails: for an orch receiver the read is now skipped, so that error is not raised there. The later steps of post, reply and forward read strands themselves. Nothing is swallowed that a refusal depended on.
- `refuseTentedMail` with sender untented: returns nil, the same answer as `refuseTentedReceiver`. Correct.
- `checkLocalSend` (post and reply to the orch): the refusal is skipped, then the relay check runs; the orch is not the relay, so nothing is counted against the Slack budget. Correct.
- `Forward` to `ly:orch-2` by a tented holder: the machine-address check runs first, then `refuseTentedMail` passes. Correct.
- `inject` / `InjectCommand` into `ly:orch` from a tented sender: still calls `refuseTentedReceiver` (`verbs.go:1060`), so it is refused. Correct.
- `post` with `Interrupt` into `ly:orch` from a tented privileged sender: `checkLocalSend` now passes, then `interruptBeforePost` → `checkMayAct` → `interruptTarget` stops the orch's turn. **Defect, finding 1.**

Findings:

1. **MEDIUM, design.** `internal/creelengine/tenting.go:167` (`refuseTentedMail`), reached through `post` at `internal/creelengine/verbs.go:188-193`.
   - Summary: the exception lets a tented privileged sender's `post --interrupt` stop the unconfined orch's running turn, though an inject into the orch, including `inject --interrupt`, stays refused.
   - Evidence: `verbs.go:171-193` runs `checkLocalSend`, which now returns nil for an orch receiver, then `interruptBeforePost`. Its only gates are `checkMayAct` and `CreelHooks` (`verbs.go:145-156`), and then `interruptTarget` interrupts the pane (`verbs.go:1154`).
   - Who can do it: `Sender.privileged()` (`seam.go:186`) admits a program, EXTERNAL or orch-strand sender. A tented run agent's process can sign as a program; it is judged tented by its pane (`tenting.go:102-114`) but is still privileged.
   - Before this change, `checkLocalSend` refused before any interrupt. The doc's new line (`doc.go:95-96`) and the pattern bullet keep injects refused but say nothing of interrupts.
   - No test row covers `post --interrupt` from a tented sender to the orch.
   - Fix: refuse `opts.Interrupt` from a tented sender to an untented receiver, which in practice means the orch exception. Either check `refuseTentedReceiver` in `interruptBeforePost`, or have the exception exclude interrupt. Add the row to `TestStore_TentedSenderMail`.

No other correctness defect found. I created no throwaway repository.

Tool calls:
1. Read `interruptBeforePost`, `interruptTarget` and `agentname.Parse`: my context lacked the interrupt path that `post` reaches after `checkLocalSend`, and how `Parse` treats the empty and three-part names.
2. Searched who launches strands with the orch role: my context lacked whether `orch-N` and `&lt;slug&gt;:orch` names belong only to orch sessions.
