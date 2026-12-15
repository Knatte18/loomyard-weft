```yaml
lens: fix-consistency
outcome: reported
```

Task: check the round-3 change set for agreement with its sibling decisions, criteria and cross-references (fix-consistency lens).

**[LOW] D5's `port <origin>` clause gives an own-user source for a command that never runs there**
- **Changed text:** `decision-record.md`, D5, the `port <origin>` clause. It now reads "read from D4's policy file on a farm-user machine and from the D1 record on an own-user machine".
- **Summary:** `lym farm entry` runs only as the forced command of a farm-user login. On an own-user machine no peer logs in, so the clause's own-user branch names a source for a command that never runs on that kind of machine.
- **Evidence:**
  - D5 line 113 says the farm-user login is the case: "Where the serving machine has a farm user, the sender logs in over SSH as the farm user".
  - D5 line 135 says the reverse: "An own-user runner, D6, starts its own server and holds outbound SSH sessions to each sender it serves".
  - D6 Bound line 193 says: "no peer logs in to an own-user machine, D5".
- **Possible fix:** drop the own-user branch, or name the farm-user machine as the only place `port` runs.
- **Note:** the review's F8 fix asked for this per-mode wording. The same per-mode wording in D7's keep-off sentence is sound, because a server runs in both modes.

I found no other inconsistency:
- D1's revoke text agrees with D4's new policy-file contents.
- D4's "reads these facts from a policy file" and D4's refusal cause agree with them.
- D5's dial of the pinned port and D6's own-user server reading the D1 record agree.
- D7's refusal cause agrees.
- The D5 Bound's `GatewayPorts no` matches the drop-in at D5 line 117 and `internal/gatecli/farmssh.go:266`.
- Assumptions line 275 still holds.
- The acceptance criteria still hold.
- The support-log Round 3 entries match the edits.

Further tool calls: none. I created no throwaway repositories.
