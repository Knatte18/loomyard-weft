```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I stepped through each function and branch the diff adds or changes.

**Per function or branch: the case I ran, and the result**

- `answererMaySettle`, sender `ly:p:raddle`: `Parse` succeeds, `MatchesRole("raddle","raddle")` is true, so it returns false and the question goes to `dispatch`. Correct.
- `answererMaySettle`, sender `ly:p:raddle-2`: `MatchesRole` takes the numbered form, so it returns false. Correct.
- `answererMaySettle`, sender `ly:p:raddler` or `ly:p:raddle-1`: `MatchesRole` is false, so it returns true and an answerer is offered. Correct.
- `answererMaySettle`, sender `ly:p:implementer`: returns true, so behaviour is as before. Correct.
- `answererMaySettle`, sender `""`, or a program sender such as `ly:LOOM` (an unparsable name): `Parse` fails, so it returns true and the old path runs. Correct; no error is swallowed, because the old path is the safe default.
- `offerAnswerer` with nil seams, or with `item.Slug==""`: it returns false before the new guard, as before. Correct.
- `offerAnswerer` for a raddle question already in `record.Answerers`: the new guard returns false before the `answering` check. See finding 1.
- `offerAnswerer` for a raddle question with `readRecord` failing: it never reaches the read and returns false, so the question goes to the orch. Correct.
- Caller `forwardPost` (`mailbox.go:328`): a false result leads to `dispatch` and then `markSent`. Correct. A failure of `markSent` leaves the message unsent, so the next tick forwards it again; that is the existing behaviour for every orch-bound question.
- `raddleProposeVerb`, parent mode, first pass in session 1: `needsNotice` is false, `NoticeSession` stays 0, nothing is posted, `notice_posted` is false and the note says "put it to your parent". Correct.
- `raddleProposeVerb`, interactive mode, first pass, with `notify` failing: it reports a failure, `NoticeSession` stays below `Session`, and the next pass posts again. Unchanged and correct.
- `raddleProposeVerb`, empty `Mode`: it counts as not parent, so the operator notice goes out. This is the pre-change behaviour for an empty mode, and `Mode` is set at the first spawn anyway.
- `raddleProposeVerb`, auto mode: it counts as not parent, so the operator notice goes out. This is pre-existing; an auto-mode agent never runs propose.
- `raddleApproveVerb`, parent mode, `Session=1, ProposedSession=1, NoticeSession=0`: it passes the notice check and goes on to the checks. Correct, and the new test row pins it.
- `raddleApproveVerb`, interactive mode, `NoticeSession=0`: it is refused, and the message names "the operator". Correct.
- `raddleApproveVerb`, parent mode, `ProposedSession=0`: the earlier check still refuses it. Correct.
- `raddleRole = agentname.RoleRaddle`: the value is still "raddle", so seat naming is unchanged. Correct.
- `raddleModeRules` in parent mode: text only; the rule to run `raddle-propose` before the ask is kept. Correct.
- New `answerer_test` block: the raddle question is posted with `Fallback` `orchStrand` and `Run` "p". `shuttle.started` stays at 5, and the forward header is `kind: question; verdict: orch` with the question quoted. It drives the real relay through `forwardPost`, `offerAnswerer` and `dispatch`, not a stub. Correct.
- New `raddleverbs_test` rows: for parent mode, `wantNotices` is nil, so the length must be 0; interactive still asserts one notice. The approve row `AParentModeProposeNeedsNoNotice` expects exit 0 and an approval. Correct.

**Findings**

1. LOW · design · `internal/relayengine/answerer.go:196`: the role guard comes before the check for an answerer that already holds the question, so that question can reach the orch twice.
   - Evidence: `answerer.go:196-204` (the guard runs before the `record.Answerers[item.ID]` check) and `mailbox.go:243-244` (a message missing from the sent list is forwarded again).
   - When it happens: an older binary started an answerer on a raddle question, and that tick's `markSent` failed. On the upgraded binary the message is forwarded again and the guard returns false, so the orch gets a direct forward while the old answerer is still running. When that answerer hands the question on, the orch gets it a second time.
   - Narrowness: it needs both the binary upgrade and a failed record write.
   - Fix: move the guard below the `answering` check, so a question an answerer already holds still reports true.

No other correctness defect was found in the changed code.

Tool calls:
- Read the dispatch switch in `mailbox.go` (lines 240–288) and grepped it for the sent and answerer checks, to see when an already offered question is forwarded again. The manifest held only the lines around `mailbox.go:328`.

No throwaway repository was created.
