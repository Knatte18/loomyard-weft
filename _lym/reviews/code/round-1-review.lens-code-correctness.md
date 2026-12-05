```yaml
lens: code-correctness
outcome: reported
```

I traced the code-correctness lens over the hand-back route the diff adds and the arbiter code it moves. Every branch I ran gives the right result, so I have no findings.

Per function or branch, the case I ran:

- `goDriver.arbiterTakesHandBack`:
  - with `Arbiter` nil it returns false.
  - with `TakesHandBack` false it returns false.
  - with `deps.Autonomy` nil the level reads off and `Decide` answers none, so it returns false.
  - full and read: lym, so it returns true.
  - halts: none, so it returns false.
  - level not read: the row's unread column is off, so it returns false.

  Correct.
- `tackle`, the hand-back branch:
  - an envelope with `Cause` set to `CauseTimeout`, or the call's own "case-brief" cause, hands back to the parent with the tackler's question, as before.
  - with `Cause` empty at full it appends a rule and calls `arbitrate(envelope)`.
  - the envelope's `VerdictPath` is always set by the tackler call (`internal/sheddriver/tackler.go:408,494`), so `HandBackPath` is never empty there.

  Correct.
- `tackle`, the escalate and resume-returned branches:
  - escalate passes the whole envelope, and `arbitrate` reads `from.CaseBriefPath`. That is the same value as the old `envelope.CaseBriefPath`.
  - `ErrTacklerResumeReturned` passes `TacklerEnvelope{}`. That is the same as the old `""`.

  Correct.
- `settleStop` with the arbiter action passes `TacklerEnvelope{}`, which is the same as the old `""`. Correct.
- `arbitrate`:
  - zero `from`: the request carries only the envelope and report, and the question is unchanged.
  - from a hand-back:
    - Judge errors: the question is the refusal text, without the way-forward clause, and then the tackler's question.
    - hand-on with an empty `outcome.Question` (the call's own timeout): the question is the tackler line alone.
    - resume: the settle outcome text changes. Every settle-record reader I found keys on `Action`, never on `Outcome`. `SettlementText` only quotes it. `SettlementEventDraft` keys on Settler and Action, so the event's class is still lym-settle and its actor the arbiter.
  - `Arbiter` nil cannot happen on the hand-back route, because the predicate needs it.

  Correct.
- `withTacklerQuestion`, with both empty, only the tackler's empty, only the arbiter's empty, and both set. Correct.
- The moved code, `withoutHandBackClause` and `noticeArbiterSettled`, is the same text, moved unchanged. Correct.
- `Eligibility` with `TacklerHandBack`:
  - with `Autonomy` empty, `cmp.Or` gives off, so it refuses with the way forward.
  - at full it passes on to the blocked-state rules. A landing halt or a decision halt is still refused, and a plain writer block is admitted.
  - a batten stop returns before the check, and batten never sets the flag.

  Correct.
- `CheckStop`, `Check` and `settleFresh`:
  - the `handBack` flag comes from `HandBackPath` not being empty, and the loom readers wire `Autonomy` (`internal/arbiterstop/arbiterstop.go:265`).
  - `settleExisting` re-checks no eligibility; that was so before this change.

  Correct.
- `Seam.Judge`, the batten `Judge` and the test seams map every field of the request. Correct.
- Restart path, `resumeOpenAttempt`:
  - a blocked stop with an open tackler attempt goes back to `tackle`.
  - the tackler's settled hand-back is re-read with its verdict path and routed to the arbiter again.
  - `Settle` then returns the existing attempt's verdict.
  - a routed hand-back records no `SettleHandBack`, so `attemptClosed` stays false.

  Correct.
- The arbiter's resume returns to the same stop: `settleExisting` refuses once the attempt is applied, and the driver hands back with the refusal and the tackler's question. That is the same behaviour as an escalation's resume. Correct.

Findings: none.

Tool calls:
1. Searched for readers of the settle record's `Outcome` text, the resets of `d.rules`, and the drive actions' routing. My context did not show whether the changed outcome text is read anywhere, or how the rule table reaches the arbiter.
2. Read `internal/sheddriver/driverules.go` lines 285–340 and `internal/sheddriver/drive.go` lines 300–330 and 400–440. I needed the routing of a blocked stop and how the rules are reset between stops.
3. Read `settleExisting` in `internal/shedarbiter/call.go` and searched for the `StopKey` definition. I needed what a repeated `Judge` returns after an applied resume.
4. Searched for the `VerdictPath` assignments in `internal/sheddriver/tackler.go`. I needed to confirm a hand-back envelope always carries its verdict path.
5. Searched for the arbiter `Autonomy` reader wiring in `arbiterstop`, `loomcli` and `shedarbiter`. I needed to confirm that `Eligibility` reads the real level for a loom run.

I created no throwaway repository.
