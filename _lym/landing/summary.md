# Report the stalls the dobby's stall watch missed, and why

Adds `docs/research/stall-watch-holes.md` and its entry in the research index.
The study reads two weeks of run records, event records and agent transcripts for runs that stood still with no one acting on them.
No code changes.

## Findings

Five stalls in four runs passed with nothing recorded, and six more were chased while the run stood on.
Five causes explain them:

1. An API error in a session's first own turn is never read:
   `Claude.ParseEvents` drops the `StopFailure` hook line, so `ReadAgentActivity` reports no error.
2. A pause set by the pre-push check holds every stall and notice without end, as a chosen hold does.
3. The chase of a halted batten run names no batten verb.
   One run stood 808 minutes this way, most of them after its work had landed.
4. A stall gets one chase and at most one post, and is never told again while it stands.
5. The piecer's `hold` verb is always refused, since an agent may pause only its own pair.

No gate hold or verify ran past its bound.
Two further causes the records show were already fixed by `03c507f52`, and the report names them as such.

## Design decisions

- Lengths are awake time, with machine sleep taken out, since the watch measures most of its bounds that way.
- A run held with a stated reason is listed apart and not counted as a stall.
- Causes are judged against the code at `e1fe472e8`, not against the build that ran at the time.

## Merge danger

**Door:** two-way
**Blast radius:** docs
