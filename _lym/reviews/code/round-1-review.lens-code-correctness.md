```yaml
lens: code-correctness
outcome: reported
```

Code-correctness lens: run each function, branch and error path the diff adds or changes with concrete inputs.

**List: per function or branch, the case run, and the result**

- `dobbyengine.adoptLegacyKnockOffs` (`internal/dobbyengine/state.go:202`):
  - Nil `Runs` map (an absent or undecodable record): the loop does nothing. Correct.
  - A run with only `severe.posts=[Build/1]`: the memory moves into `KnockOff` and `LegacyKnockOff` is zeroed. Correct.
  - A run with both keys non-empty: `KnockOff` is kept and the legacy memory is dropped. This is a stale memory after a rollback and re-upgrade (finding 2).
  - A run with only `knock_off`: skipped. Correct.
- `dobbyengine.knockOffEmpty` (`state.go:219`):
  - A zero `KnockOffState` reads as empty, and any one of `Posts`, `Stalls`, `HeldAt` or `LiftedAt` set reads as non-empty. Correct.
  - A `RowSight` with an empty `Row` but `HistoryLen` or `Since` set reads as empty. Producers set the row sight together with `Row`, so this is not a defect.
- `ReadState` with a decode error (`state.ErrDecode`): `current` is zero and the adopt step does nothing, so the error path is unchanged. Correct.
- `UpdateState` with a `mutate` error: the adopted copy is thrown away and `State{}` and the error are returned, so nothing is written. Correct.
- `UpdateState` with a legacy record: the adopt step runs before `mutate`. The declared `severe` field is zeroed and `omitzero` leaves it out of the output. `internal/state` merges map values key by key and adds no key the new value lacks (`internal/state/doc.go:23-26`), so `severe` is not re-added. Correct, and `state_test.go:52` covers it.
- `knockOffs`, `knockOffRun`, `chaseStall`, `holdKnockOffs`, `openPosts`, `sameKnockOffs`, `saveKnockOffs`, `readKnockOffStop`, `readStopStall`, `settlingLive`, `remindOfKnockOffs`, `openKnockOffs`, `chasedHold`, `piecerTakesStall`, `handOnPiecerStop` and `sendPiecerLine`: renames only. Each `Fail`/`Recover` episode key is unchanged; only the message text changed. Same behaviour.
- `knockOffHaltLine` and `stallPostLine`: `knockOffPrefix` is `"[operator] knock-off"` (no trailing space) and the format `"%s %s %s:"` adds the space, giving `"[operator] knock-off task Build/1: …"`. It opens with `slackengine.KnockOffPrefix`, which `TestKnockOffs_OperatorVerdictIsPosted` asserts. Correct.
- Gate stall line (`runstall_test.go:430` case): `"[operator] knock-off " + key`. Correct.
- `remindOfKnockOffs` line `"task: knock-off Build/1 open for N minutes"`: it does not open with `KnockOffPrefix`, so the operator is not mentioned, as intended. Correct.
- `slackengine.knockOffHeader`:
  - `"[operator] knock-off task Plan-Write/1: x"` gives slug `task`, key `Plan-Write/1`.
  - `"[operator] knock-off task"` gives `task` with an empty key.
  - `"[operator] knock-offtask"` returns false.

  Correct.
- `outbound.postMessages` mention check: renamed only. Correct for the new prefix. A body that opens `"[operator] severe halt …"` now gets no mention (finding 1).
- `creelengine.openingSlug`:
  - `"[operator] knock-off fix-login: x"` gives `fix-login`.
  - `"[operator] knock-off"` gives `""`, since the length guard needs a word after the phrase.
  - `"knock-off fix-login"` gives `""`.

  Correct.
- `reportengine.operatorWait`:
  - `"[operator] knock-off alpha gate: first"` gives `("knock-off", "alpha")`.
  - `"[operator] knock-offalpha"` gives `""`.

  Correct.
- `hubevents.Event.UnmarshalJSON`:
  - Kind `severe-post` becomes `KindKnockOff`, and `kind` is a known key, so it is not copied into `Unknown`. The raw line is kept by `parseLines`, so no rewrite changes it. Correct.
  - Kind `knock-off` stays as is. Correct.
  - Malformed JSON returns the error. Correct.
- `hubevents.importantKinds` and `reportengine` `DigestGroup.add` with a decoded legacy event: the kind is now `knock-off`, so it is important and counts as halted. Correct.
- `stopclass.Settle`: renaming `knockOffHaltAtRow` left the value at 3, so the `haltsAtRow` 2 and 3 boundaries are unchanged. Correct.
- `stopclass` `ActionKnockOff` row: the verdicts (`none`, `none`, `lym`; unread `off`) are unchanged, and `lymActs(ActionKnockOff, …)` answers as `ActionSeverePost` did. Correct.

**Findings**

1. **MEDIUM**, design. `internal/slackengine/knockoffmention.go:40`, `internal/creelengine/slackpost.go:23` and `internal/reportengine/digest.go:21`.
   - Summary: an `[operator] severe halt &lt;slug&gt; …` line still reaching the relay gets no operator mention, no slug on its Slack-post event and no digest wait. Two senders can still produce it while the upgrade lands: an orch session launched before the upgrade, which still holds the old `role-autonomy.md` in its context, and a dobby on a machine that has not upgraded yet. In both cases a stop that waits for the operator is posted to Slack without the mention that notifies their phone.
   - Evidence: `knockOffHeader` matches only `KnockOffPrefix` (`knockoffmention.go:40`), and the outbound mention depends on it (`outbound.go:212-213`). The change description's design decision covers only the digest's old texts (`_lym/landing/summary.md:33-34`), not the mention.
   - Fix: also accept the former `[operator] severe halt ` prefix in the relay's mention check, and in `openingSlug`, as a legacy reader. Alternatively, record why the gap is accepted.
2. **LOW**, design. `internal/dobbyengine/state.go:202-213`.
   - Summary: after a rollback to an older build and a re-upgrade, the stale `knock_off` memory wins over the fresher `severe` memory. `internal/state` keeps `knock_off` as an unknown nested key while the older build rewrites `severe`. `adoptLegacyKnockOffs` keeps a non-empty `KnockOff` and drops the legacy one, so stalls chased under the older build can be chased and posted again.
   - Evidence: `state.go:207-212`, and `internal/state/doc.go:23-26`, which says map values merge key by key and keep unknown keys.
   - Fix: on a conflict, prefer the legacy memory, which an older build can only have written after the new key, or merge the two. Alternatively, accept the gap: the change description already calls the door one-way.

Tool calls:
1. `sed`/`grep` over the `KnockOffState` and `RowSight` structs, the rest of `hubevents.Event.UnmarshalJSON` and `internal/state/doc.go`'s merge rules. My context lacked the full field lists for `knockOffEmpty`, the code after the kind remap, and whether unknown keys nested in `runs` survive a rewrite.

No throwaway repositories were created.
