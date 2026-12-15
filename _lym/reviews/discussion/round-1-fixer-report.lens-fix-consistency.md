```yaml
lens: fix-consistency
outcome: reported
```

Task: the fix-consistency lens. I checked whether the round-1 changes agree with the sibling decisions, criteria and cross-references they touch.

1. LOW. **The D6 acceptance criterion is stale against the rewritten D6.** The changed D6 adds subordinate ids, so no owner or group bit of an operator's file applies to a run. Its start probe now also checks the `/etc/subuid` and `/etc/subgid` entries and AppArmor. The criterion still reads "a run in own-user mode cannot read a file under the serving user's home, and that the start probe refuses own-user mode without unprivileged user namespaces". Nothing pins the new bound against an operator file outside home with mode 0600, which is the case F3 is about. Nothing pins the refusal when there is no subordinate range either.

2. LOW. **Open risks still lists only unprivileged user namespaces.** The line reads "D6 rests on OSL46 allowing unprivileged user namespaces…". The changed D6 now also rests on `newuidmap`/`newgidmap` and on the operator's subordinate ranges on OSL46, which also can't be checked from Neve. The risk line was left as it was; F14 itself is the parent's call.

3. LOW. **D4 says serving starts at the first approval, but D5 now needs a setup-script rerun too.** D4's untouched text reads "A machine serves from its first approval on, in farm-user mode, once the farm user exists". The changed D5 says a peer's key reaches the farm user's `authorized_keys` only when the operator reruns the setup script, and that `approve` names that rerun as the way forward. D3's changed text names the rerun as well, but D4 doesn't.

4. LOW. **The new `lym farm entry` verb is missing from the Constraints and D10 lists.** The `PATTERN-cli-cobra` line names only `lym peer` and `lym farm watch`. The D10 docs list and its Review criterion don't mention the forced-command login or the subordinate-id isolation that D5 and D6 now rest on.

5. LOW. **The relay's no-hub listing doesn't check approval, though its per-hub sessions do.** The changed D5 says a session naming no hub gets every hub that is on and names the peer, with no check that the sender's record approves the peer. The per-hub refusal right after it does check approval, and so does D5's Bound ("for a peer the sender approves"). After a revoke the forced-command line is gone, so this matters only if the line outlives the record.

No further tool calls made; no throwaway repositories created.
