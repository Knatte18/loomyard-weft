```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: checking that the round-1 change set agrees with the sibling text it touches.

**Findings**

1. **MEDIUM.** The D1 Bound's new acceptance sentence ("on a machine with Slack and the button on the relay posts it after its two-minute handover") disagrees with the fallback Constraint it rests on.
   - That Constraint, which this round left unchanged, says the relay "holds `peer-unapproved` for a machine no `lym approve` approved".
   - So on a Slack machine with the button on, the relay posts only for a machine that `lym approve` approved. For any other machine it holds the message, and the message comes back at the hour.
   - The Bound names the button and leaves out the `lym approve` condition.

2. **LOW.** The new `PATTERN-test-stand-ins` Constraint says "so the post and reply rows run in creelcli". The rewritten D1 criterion asks for "One row in `TestCreelCLI`" that covers both the post and the reply. The plural "rows" in the Constraint and the "One row" in the criterion should match.

3. **LOW.** The D2 criterion lists the wording for each meeting state, but it misses some cases that D2's rewritten list now names:
   - D2's first case is "no meeting, or a meeting whose other side does not approve this machine". The criterion says only "`lym peer approve` with no meeting" and drops the not-approving meeting.
   - D2 adds a fourth case, "with a record that does not read: the read error". The D2 criterion names no wording for it.
   - The unchanged second D1 criterion expects that record to give "the Slack readiness check's refusal" with nothing more. D2 now adds the read error beside it, so that criterion is stale.

4. **LOW.** In Scope, the "Out" bullet ("The peer service, the link protocol, the meeting record's format and the peer approval") sits beside the new "In" bullet, which adds the meeting record's `linked` and `mail` state to `lym peer list`.
   - This is not a contradiction: `peercli` is not the peer service, and the format is unchanged.
   - Still, nothing says that `lym peer list` reads the record through `peerservice.ReadMeetings` without changing the record. D4 says it in passing. A reader of Scope alone may take the "In" bullet as reaching into the excluded peer service.

I made no further tool calls and created no throwaway repositories.
