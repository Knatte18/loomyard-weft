```yaml
lens: code-correctness
outcome: reported
```

I ran each function and branch the diff adds or changes with a concrete input, including the failure of each call it makes. I found one MEDIUM, four LOW and one NIT finding.

**Functions and branches checked:**
- `autonomyengine.offerAnswerer`
  - Nil seam, empty slug, level unread, `halts`: each returns false and the question goes to the orch. Correct.
  - Start fails: logged once, returns false, question dispatched. Correct.
- `startAnswerer`
  - `LoadConfig`, `Resolve`, `EngineName`, `Run`, `RemoveAll`, `MkdirAll` or `Start` fails: error returned, the orch gets the question. Correct.
  - `putAnswerer` fails after `Start`: the strand is stopped. Correct.
  - Called again for the same question id: wrong (F2).
- `settleAnswerers` with an empty record: no-op. Correct.
- `settleAnswerer`
  - Original settled, moved or gone: stop, drop. Correct.
  - Run left the dobby: settled unanswered. Correct.
  - `answer` at `full`: relayed. At `off`: handed on with the answer as reason. Correct.
  - `escalate`: handed on. Correct.
  - Unreadable verdict before the deadline: waits. After it: handed on. Correct.
  - No verdict past the deadline: handed on. Correct.
  - Entry already carrying `HandOn`: wrong (F3).
- `readAnswererVerdict`
  - Missing file: not written. Empty `answer`, empty `reason`, unknown verdict, non-string answer: errors. Correct.
  - Truncated mid-write YAML that still parses: relayed as truncated. Not raised, since the Write tool writes the whole file.
- `relayAnswer`
  - Stencil read fails: the entry stays and is retried. Correct.
  - Reply refused because the answer is too long: wrong (F1).
- `startHandOn` with the send failing: the reason is kept and retried next tick. Correct.
- `handOnQuestion`
  - No orch recorded: error, retried. Correct.
  - Removing the entry fails after the forward went out: wrong (F3).
- `stopAnswerer` with an empty GUID: no-op. Correct.
- `answererDeadline`
  - Wait read fails: the deadline stands. Correct.
  - Nil `Shuttle`: panics (F4).
- `forwardPost` / `markHeld` / `forwardsOriginal`: answerer ids are marked tended, and a chase on a question an answerer works on adds no item. Correct.
- `writeForward` with a hand-on: the note and the quoted reason are added, and a stencil read error is returned. Correct.
- `claudeengine.addReadOnlyEditDeny`
  - Settings without hooks: decode error. Unreachable, since `buildSettings` always writes hooks. Correct.
  - Re-marshal escapes HTML: harmless, because the manifest decodes the commands (`manifest.go:86`, `slices.Contains`). Correct.
- `readOnlyEditDenyCommand`
  - No output files: always denies. One or two files: allows exactly those paths. Correct.
  - A path with a quote: `jsonStringContent`, then `QuoteMeta`, then `shQuote`. Correct.
- `steerReadOnlyEditDeny`: a path holding a forbidden character is dropped from the steer. Correct.
- `bracketBody` / `notWordFrom`
  - The `list` / `list-full` dash branch: the dash goes last in the bracket. Correct.
  - `/dev/null` and its prefix `/dev/nul`: the word-end rule holds. Correct.
- `readOnlyWritePattern` on `>&file`: wrong (F5).
- `readOnlyGitIn` on the `branch` forms (`-l 'x'`, `--list`, `--show-current`, `-a -d x`, `topic`): correct.
- `readOnlyLymIn` on `config --resolved` against `--set` / `--unset` / `--apply`: correct.
- `RenderRoleFile`
  - Stale removed file present or absent: deleted or skipped. Correct.
  - Remove fails: error before the role is written. Correct.
- `dobbyengine.LoadConfig` with `answerer_timeout_min: 0`: refused, naming the key. Correct.
- `buildSettings` doc comment: wrong (F6).

**Findings:**

- **F1 — MEDIUM, design — `internal/autonomyengine/answerer.go#relayAnswer`**
  - An answer creel refuses as too long is dropped, and nothing hands the question on.
  - Creel checks a reply's line against `boundaryClaimBudget`, 8 KiB (`internal/creelengine/verbs.go:504`, checked in `ReplyWith`, `verbs.go:335`). The refusal names the way forward: mail a file's path (`verbs.go:62`).
  - `relayAnswer` treats every daemon refusal as a drop: it removes the entry at `answerer.go:390-393`.
  - The question then stays with the module with no answer and no reason. `markHeld` stops marking it, so it reaches the orch only through creel's fallback sweep, if the message carries a fallback. Otherwise the asker waits.
  - Nothing bounds the answer's length: the answerer stencil sets no limit.
  - Fix: on a refusal, call `startHandOn` with a reason naming the refusal. Or write the answer to a file in the answerer's directory and reply with its path under the instruction.

- **F2 — LOW, design — `internal/autonomyengine/answerer.go#offerAnswerer`**
  - A question taken again starts a second answerer and orphans the first.
  - `forwardPost` appends to `Sent` only after the answerer started (`mailbox.go`, `forwardPost`). If that update fails, the read stays unacknowledged and the next tick calls `startAnswerer` again.
  - That call has no check for an existing `record.Answerers[item.ID]`. `RemoveAll` deletes the first answerer's directory, and `putAnswerer` overwrites the entry, losing the first strand's GUID. The first strand is never stopped, and it may write into the new directory (`answerer.go:221-252`).
  - Fix: in `offerAnswerer`, read the relay record. When `Answerers` already holds `item.ID`, report true without starting.

- **F3 — LOW, design — `internal/autonomyengine/answerer.go#handOnQuestion`**
  - A failed entry removal after a successful hand-on forwards the question to the orch a second time.
  - `dispatch` sends the question to the orch and records the forward, and only then does `removeAnswerer` run (`answerer.go:432-436`). If that removal fails, the entry keeps `HandOn`.
  - The next tick's `settleAnswerer` goes straight to `handOnQuestion` (`answerer.go:293-294`). It skips `originalStateOf` and the run-left check, so it dispatches again.
  - Fix:
    - In `settleAnswerer`, run the original-state check before the `HandOn` branch.
    - In `handOnQuestion`, first check whether `record.Forwards` already holds an entry with this `OriginalID`. If it does, only remove the answerer entry.

- **F4 — LOW, design — `internal/autonomyengine/answerer.go#answererDeadline`**
  - The settle path panics on a nil `Shuttle`.
  - `answererDeadline` and `stopAnswerer` call `m.deps.Answerer.Shuttle` unconditionally (`answerer.go:369`, `444`). Yet `AnswererDeps` documents a nil `Shuttle` as supported (`answerer.go:59`).
  - A relay record holding answerer entries, read by a module built without the seams, panics in `Tick`.
  - The one production caller (`beamcli/dobbyautonomy.go:55`) sets the seams, hence LOW.
  - Fix: in `settleAnswerers`, return early when any answerer seam is nil, or guard both calls.

- **F5 — LOW, design — `internal/shellguard/readonly.go#readOnlyWritePattern`**
  - `cmd >&file` passes the read-only write row.
  - The redirect target excludes any word opening with `&` (the `firstExcluded` `"&"` at diff lines 205-206). In bash, `>&word` with a non-numeric word sends stdout and stderr to the file `word`.
  - Fix: exclude only an `&` followed by digits or `-`, for example by adding the alternative `&[^0-9[:space:]-]` to the target group. Add a deny row `"echo x >&out.txt"`.

- **F6 — NIT, consistency — `internal/shuttleengine/claudeengine/settings.go#buildSettings`**
  - The doc comment says "PreToolUse always ends with the web hook" (diff 021, lines 491-492). A read-only launch now appends the edit deny after that hook.
  - Fix: reword the sentence to exclude the read-only edit deny added after `buildSettings`.

**Tool calls:**
1. `claudeengine/manifest.go` and `settings.go` grep: how the manifest detects installed hook commands. My context lacked it, and it was needed to judge the re-marshal in `addReadOnlyEditDeny`.
2. `creelengine/verbs.go` 20-75, `IsDaemonRefusal`, `Reply` definitions, `autonomyengine.New` callers: the creel limits and the refusal class `relayAnswer` relies on, and the production constructor for F4. My context lacked all of these.
3. `creelengine/verbs.go` 335-375 and `boundaryClaimBudget`: whether `ReplyWith` checks the line against the hook budget, and the budget's value. My context lacked both.

I created no throwaway repository.
