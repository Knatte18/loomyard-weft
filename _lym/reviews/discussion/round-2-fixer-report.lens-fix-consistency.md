```yaml
lens: fix-consistency
outcome: reported
```

Task: check that the change set agrees with its surroundings (fix-consistency lens).

**1. LOW: D15 states the deploy's restart two ways**
- **Changed text:** D15, "It does so after every production deploy that installed `lym`: also on a machine with no release key, after a failed release gate and when HEAD moved."
- **Problem:** The kept sentence just above it still says "The first deploy of the new build, `lym peer join` and the far side's `lym peer admit` (D5) therefore each restart a peer service that has recorded no build (D7)." One sentence limits the restart to the first deploy and the next says every deploy. The condition "has recorded no build" reconciles them, but the new sentence does not repeat it. Read alone, it has every later deploy restart the service, beside D7's own restart, which waits for relayed runs to end.
- **Evidence:** D7, "It first takes no new run and waits until no run it relays is active."

**2. LOW: D15's list of what ends the wait is shorter than its own list of restarters**
- **Changed text:** D15, "A machine that starts neither after such an install keeps today's peer service until its next gate call, `lym peer join` or boot."
- **Problem:** The same section and the extended Review bullet also name the deploy tool and `lym peer admit` as restarters. Both are missing here.
- **Evidence:** the Review bullet, "the deploy tool, `lym peer join`, `lym peer admit`, the start of a farm listener and the start of an own-user farm server each restart a peer service of today's build".

**3. LOW: D6's new rationale is wider than D3 and D5**
- **Changed text:** D6 Rationale, "since neither Tailscale nor SSH tells apart the processes at its ends."
- **Problem:** D3 makes this claim for Tailscale alone. D5 gives SSH a key per machine and a pinned host key, so the SSH half has no support in the record.
- **Evidence:** D3 Rationale, "It does not tell apart the processes on that node". D5 step 3, "this machine's key for it, restricted to the forced command `lym peer link <machine>`", and step 4, "later sessions accept that host key alone".

These agree with the change set:
- D4's port-proxy rules
- D8's block over a proven key
- D11's first round
- D7's first-upgrade bullet and its acceptance row
- the `PATTERN` rows
- the first Constraint
- the two added entries, against the removed Open risks bullet and the ledger line

I made no further tool calls and created no throwaway repositories.
