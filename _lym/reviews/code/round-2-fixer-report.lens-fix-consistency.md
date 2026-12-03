```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency self-check of the F1 and F4 change set against its surrounding docs, comments and records.

1. **MEDIUM**: `accountenv.go`, `resolveLaunchAccount` doc ("so the launch runs on the account the transcript was carried to"), and the added `claudeengine/doc.go` sentence ("so both land on one account").
   - Both state an unconditional guarantee that the code does not hold. The fix only makes the two picks take the same session inputs.
   - Each is still a separate live pick over usage records, sample logs and the ledger.
   - The sibling `launchConfigDir` doc in the same file says "An auto pick may differ at the launch when the usage records change in between."
   - The review's F1 `fix` also names this as an unverified residual risk.

2. **LOW**: `accountenv.go`, the `launchRequest.session` field comment.
   - It still reads "the kind and model of the launch's session, which an auto pick weighs and records."
   - With the new `launch.resume` branch, a resume's pick neither weighs nor records it, because `launch.session = activeLaunch{}` replaces it before `unboundAccount` or `settleRow`.

3. **LOW**: `_lym/landing/summary.md:57`, the twin left unchanged.
   - It says "A resume whose spec names no run directory, such as a session started outside a shed run, resolves its account afresh as before."
   - Such a resume, and one whose record decides nothing, now picks as for a session of no known kind and records its pick with no kind or model. The design-decision list does not say so.
   - Editing it would need `lym loom validate-description` afterwards.

Nothing else disagrees in what I checked: the `Prepare` doc, the `startReady`, `tick` and `clearStaleAccountWaits` docs, the `dobbyengine/doc.go` account-admission bullet, the `state.go` `AccountWait` comments, and the new test rows.

Tool calls:
- Grep over `dobbyengine/doc.go`, `state.go`, `loop.go`, `docs/reference/claude-accounts.md` and `summary.md` for wait, hold and resume statements: my context held none of these sibling texts apart from slices of `loop.go`.
- `sed` reads of the matched spans in `dobbyengine/doc.go`, `state.go`, `loop.go` and `summary.md`, plus a grep for adopt-hold statements: the grep lines alone did not show the surrounding sentences.

I created no throwaway repositories and edited nothing.
