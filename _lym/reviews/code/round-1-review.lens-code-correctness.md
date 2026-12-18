```yaml
lens: code-correctness
outcome: reported
```

Task: correctness review of the code the diff changes (code-correctness lens).

**Cases run (function or branch — input — verdict)**

- `triageagent.Start`, empty `Notes`: refuses before any launch. Correct.
- `triageagent.Start`, `StartNamed` fails inside the lock: no GUID, nothing written, error returned. Correct.
- `triageagent.Start`, launch succeeds but the record write fails: strand stopped, error returned. Correct.
- `triageagent.Start`, record already stands: `*StandsError`, no launch (`UpdateJSON` writes nothing when `mutate` errors, state.go:182-184). Correct.
- `triageagent.Start`, record stands but does not decode: `ErrDecode` comes back as a plain error, not a refusal kind. Correct as documented.
- `triageagent.Update`, no record or another strand's GUID: writes nothing, returns nil. Correct.
- `triageagent.Remove`, record or lock missing: no error. Correct.
- `triageagent.Write`, current file does not decode: fails, because `UpdateJSON` reads the current file first (state.go:177-180). **Defect**, see F1.
- `standingTriageAgent`, older-build entry plus a decodable bare record: record written, entry cleared, agent concluded. Correct.
- `standingTriageAgent`, older-build entry plus an undecodable bare record: stuck. **Defect**, F1.
- `standingTriageAgent`, no entry and a bare record without deadline or dir: removed with no mail. Correct.
- `standingTriageAgent`, no entry and an undecodable record: removed. Correct.
- `standingTriageAgent`, `UpdateState` fails after the `Write`: `found=false` and an error; next tick rewrites the same kept record. Consistent.
- `triageAgentStands`, `ErrDecode`: counts as standing; the concluder removes the record at the end of the tick. Correct.
- `concludeTriageAgent` with `endTriageAgent`, mark-ended `Update` fails: no stop, no settle; retried next tick. Correct.
- `concludeTriageAgent`, record already removed: `Update` is a no-op, so it stops the strand and returns true. Harmless.
- `settleTriageAgent`, `UpdateState` succeeds then `Remove` fails: next tick settles again, `markListed` is idempotent, and the settle line was not posted on the failed tick. Correct.
- `oweTriageHandOn`, `Update(HandOn)` fails: record stays ended with no hand-on, and the report is re-read next tick. Correct.
- `postTriageHandOn`, mail succeeds but the `Mailed` mark fails: the in-memory GUID guard stops a second mail in this process. Only a restart inside that window mails twice. Acceptable.
- `postTriageHandOn`, `Mailed` already true: skips the mail, marks the notes listed, removes the record. Correct.
- `postTriage`, success: left-out fresh and due notes marked listed; taken notes wait for the conclusion. Correct.
- `postTriage`, `no-note`: every note marked listed, line dropped, nothing mailed. Correct.
- `postTriage`, `agent-live`: line held, notes stay fresh. Correct.
- `postTriage`, any other refusal: line posted with the refusal quoted. The wording conflicts for the level refusal, F3.
- `sweepStep`, a refusal that persists (worktree-level refusal, model error): a child runs on every tick forever and nothing is marked swept. **Defect**, F2.
- `triageStart`, payload `null`: decodes to no notes and is refused. Correct.
- `triageStart`, `["x"]` as a note: the second unmarshal fails and the error is reported. Correct.
- `triageStart`, unknown key at either level: refused. Correct.
- `triageStart`, duplicate slugs: accepted. F5.
- `triageStart`, level `"off"`: read as `halts`. Matches the accepted stamps.
- `triageStart`, autonomy reading not read and no refusal: refused. Correct.
- `triageStart`, every note left out: `no-note` with `left_out`. Correct.
- `triageStandsRefusal`, record marked ended: `agent-ended`. Correct.
- `triageStandsRefusal`, liveness does not read: counts as live. Correct.
- `triageStandsRefusal`, strand dead but record not ended: `agent-ended`. Correct.
- `refuseOffWorktreeOwner`, beam with no owners entry: owner is empty, so it proceeds. Same as the dobby's own check (dobbydeps.go:477). Correct.
- `runLymVerb`, child exits non-zero with an envelope: nil error and the refusal is read. Correct.
- `runLymVerb`, child prints nothing: error carrying stderr. Correct.
- `runLymVerb`, last decodable line is `null`: zero envelope, so the dobby posts the line with an empty refusal. Edge only, not raised.
- `readReleaseOffers` and `offerDrafts`, stored digest in `Offered`: becomes standing under the revised key with no re-offer. Correct.
- `offerDrafts`, stored digest in `Pending`: converted with `Since` kept. Correct.
- `revisedKey`: project slug prepended without mutating `Tasks`. Correct.
- `isDigest("")`: false. Correct.
- `offer`, re-read plan no longer holds a task in `Drafts`: offer dropped. Same as before.

**Findings**

1. **MEDIUM, design** — `internal/triageagent/record.go`, `Write`, as called by `standingTriageAgent` in `internal/dobbyengine/triageagent.go`.
   - Summary: an older build's kept agent beside an undecodable triage record is never concluded, and it holds every module triage line forever. `Write` goes through `state.UpdateJSON`, which reads the current file and returns `ErrDecode` before `mutate` runs (state.go:177-180). So the carry-over fails on every tick and is logged once. Meanwhile `triageAgentStands` answers true on `ErrDecode`, so no line starts.
   - The decision record says a crash of an older build can leave exactly such a record.
   - `Write`'s doc says it writes "in place of whatever stands there", which it does not do for an undecodable file.
   - Fix: make `Write` replace the file without decoding it, for example a `Remove` then a write under the lock.
   - Evidence: state/state.go:166-188; the diff of record.go `Write`; the diff of dobbyengine/triageagent.go `standingTriageAgent` and `triageAgentStands`.

2. **MEDIUM, design** — `internal/dobbyengine/triage.go`, `sweepStep`.
   - Summary: a refusal that will not clear makes the dobby spawn `lym board triage start` on every tick indefinitely. Examples are the worktree-level refusal for a prime at `halts` holding a note at `full`, or a model that does not resolve.
   - Only `no-note` and the left-out notes get marked swept. Every other refusal returns after `stepFailed`, which logs once per episode, so the same candidates come back on the next tick and each child reads the whole board again.
   - `postTriage` stops after one post because posting marks the notes listed; the sweep has no such stop.
   - Fix: mark the line's notes swept, or back off, on a refusal that is neither `agent-live` nor transient.
   - Evidence: the diff of triage.go `sweepStep` (the `swept` and `err` branches); the diff of triagestart.go level refusal.

3. **LOW, design** — `internal/dobbyengine/triage.go`, `postTriage`, default refusal branch.
   - Summary: when the verb refuses because the worktree's own level gives the module no `note-to-task` step, the posted line still carries the module ask ("notes to bundle into darn tasks, releasing…"). It also appends the refusal, whose way forward says to put the notes to the operator. The orch receives two contradictory instructions.
   - Evidence: the diff of triage.go `line += "; the triage agent did not start: "…` after `triageLine(group.module…)`; the diff of triagestart.go level refusal message.

4. **LOW, design** — `internal/boardcli/triagestart.go`, `triageStart` note loop.
   - Summary: duplicate slugs in the payload are accepted. The note is taken twice, the record's `Listing` holds it twice, and `releaseWaits` words the second copy as waiting on "the task made from `&lt;itself&gt;`".
   - Evidence: the diff of the triagestart.go loop over `request.Notes`; items.go `releaseWaits` over `listed[:i]`.

5. **LOW, design** — `internal/beamcli/lymchild.go`, `runLymVerb`.
   - Summary: the child inherits the dobby's environment, including `agentname.StrandNameEnv` of whatever session spawned the dobby. `spawnDetached` sets no `Env` (dobbyengine/start.go:320-324). So the verb records that session as `Starter` and judges it against the run-agent-session refusal. Not confirmed reachable: I did not check whether any run session spawns a dobby.
   - `verifytree` strips this variable for its own children (verify.go:501).
   - Evidence: lymchild.go `command` with no `Env`; dobbyengine/start.go:320-324.

No throwaway repositories were created.

Tool calls:
1. `battencli.primeAccess` (to see what reed geometry `TriageShuttle` builds), the dobby's spawn env in dobbyengine/start.go, and `state.UpdateJSON`'s read-before-mutate behaviour. None was in the manifest.
2. Uses of `StrandNameEnv`, other callers of `Owners.Effective`, and the `Owners.Entries` definition: to judge child-env inheritance and the beam-owner fallback, which the manifest did not cover.
