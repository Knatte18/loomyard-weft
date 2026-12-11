---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:168
    origin: handler
    carries: F2
    summary: "D7's fix for F2 pins a false premise: refs/remotes/origin/HEAD keeps no reflog of its own (the live store's logs/refs/remotes/origin/HEAD is 0 bytes), and the 20036 that `git reflog show refs/remotes/origin/HEAD | wc -l` printed is git resolving the symbolic ref to refs/remotes/origin/main's reflog, so every later round repeats the check against a wrong fact"
    fix: "In D7 (decision-record.md:168-169), replace the sentence beginning \"In that layout `refs/remotes/origin/HEAD` points at the board's tracking ref and keeps its own reflog of its moves:\" and ending \"as for `refs/remotes/origin/main`.\" with: \"In that layout `refs/remotes/origin/HEAD` is a symbolic ref to the board's tracking ref, and its own reflog is empty: in the live store `loomyard-weft/.git/logs/refs/remotes/origin/HEAD` is 0 bytes, and `git reflog show refs/remotes/origin/HEAD` resolves the symbolic ref and prints `refs/remotes/origin/main`'s reflog, which is why the two counts matched.\" Keep `refs/remotes/origin/HEAD` in D7's expiry list as a guard that acts on no entry today, and keep the one-repository sentence after it. Unverified, not probed: whether `git reflog expire` on a symbolic ref acts on its own log or its target's; either way the expiry stays harmless."
  - id: F2
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:185
    origin: lens:existing-paths
    carries: F12
    summary: "D8's fix for F12 keeps the last outcome 'beside the job's per-hub stamp, so the previous attempt is the hub's', and D4 contrasts it with 'the cache trim's stamp is per machine'; but the cache trim's stamp is dobbyengine.State's CacheTrim field in the prime worktree's .lym/beam/ State record (internal/dobbyengine/state.go:81-82, internal/dobbyengine/geometry.go:59-60), one record per hub on each machine, and the record names no store the hub's machines share, so on a hub with no prime owner, where D4 lets every machine's dobby try, D8's bound holds per machine, not per hub"
    fix: "In D8 (decision-record.md:185-187), replace \"The dobby keeps the last outcome and its day beside the job's per-hub stamp, so the previous attempt is the hub's,\" with \"The dobby keeps the last outcome and its day beside the job's stamp in the prime dobby's State record under the prime worktree's `.lym/beam/`, so the previous attempt is this machine's,\" and replace the bound's \"a day writes at most one line per change of outcome\" with \"a day writes at most one line per change of outcome on each machine that tries\". In D4 (decision-record.md:82), replace \"The job keeps its own stamp per hub; the cache trim's stamp is per machine.\" with \"The job keeps its own stamp in the same State record as the cache trim's, `dobbyengine.State`, one per hub on each machine.\""
prior:
  - id: F1
    status: resolved
    answer: "D6 now has the engine read every reflog value through gitrepo.Repo.Reflog and pass them to the verdict, with the evidence at internal/gitrepo/pushdestination.go:147 and internal/fabriccore/rewrite.go:43, which the code confirms; the D6 table carries the squasher's own realign row, and the flow test checks the first clone ends level."
  - id: F2
    status: open
    answer: "The bound and the --expire=never --expire-unreachable=now form went in and hold, but the fix pinned a false premise about origin/HEAD's own reflog; carried as F1 at LOW."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
    answer: "The fixer's correction holds: gc.reflogExpireUnreachable counts from the entry's own timestamp, the fetch that recorded the last-held tip, and D6 states that bound with the reflog evidence."
  - id: F8
    status: resolved
  - id: F9
    status: resolved
    answer: "Settled by the added entry \"Operator confirms the design: squash at the first dobby action of a new day\"."
  - id: F10
    status: resolved
  - id: F11
    status: resolved
    answer: "The fixer's choice holds: reading the effective day from the chain that ends at the last-held tip follows D2's rule, which derives a day from the commit's own predecessors."
  - id: F12
    status: open
    answer: "The changed-outcome rule went in, but the per-hub stamp it rests on does not exist; carried as F2."
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
---

### [LOW] D7 pins a false fact about origin/HEAD's reflog

**Location:** `_lym/discussion/decision-record.md:168`

**Issue:** Round 1's F2 asked D7 to expire `refs/remotes/origin/HEAD`'s reflog, on the premise that it held its own 20,036 entries.
That premise is false.
In the live store, `loomyard-weft/.git/logs/refs/remotes/origin/HEAD` is 0 bytes.
`refs/remotes/origin/HEAD` is a symbolic ref to `refs/remotes/origin/main`, so `git reflog show refs/remotes/origin/HEAD` printed the target's reflog; that is why the counts matched.
The fix wrote the false premise into D7 as a pinned tool fact.
Expiring the empty log harms nothing, but a later reader who checks the pin finds it wrong.
Every lens reported it: walkthrough W3, existing-paths F-D, bound-breaker 2, and interactions as a side note.

### [LOW] D8's per-hub stamp has no home

**Location:** `_lym/discussion/decision-record.md:185`

**Issue:** D8's changed-outcome bound rests on a stamp D4 calls per hub, which D4 contrasts with a cache-trim stamp it calls per machine.
Both stamps would sit in `dobbyengine.State`, the prime worktree's `.lym/beam/` record, which exists once per hub on each machine (`internal/dobbyengine/state.go:81-82`, `internal/dobbyengine/geometry.go:59-60`, `internal/dobbyengine/cachetrim.go:78-85`).
On a hub with no prime owner recorded, D4 lets every machine's dobby try, and each one then keeps and writes its own outcome lines.
Interactions F-I1, bound-breaker 3 and existing-paths F-C reported it.

## Below the incremental bar

This round is incremental, so a new finding may be raised only at BLOCKING and only on a changed hunk.
The items below are real, and none of them meets that bar.
None is raised: each sits on a hunk this round left unchanged, at a severity below BLOCKING.
They are listed so the run's parent can weigh them.

- Open risks, third bullet: a lym without D6 does not skip its Bolt pull.
  On the first squash, the parentless baseline makes `gitrepo.Repo.MergeBase` fail with "have no common ancestor" (`internal/gitrepo/ancestry.go:63-64`, `internal/fabricengine/replay.go:590-592`), so every board write on that machine errors.
  On later squashes, today's replay re-applies the window's commits onto the new tip.
  The operator's call on when to turn on the switch rests on this risk line (bound-breaker 1, existing-paths F-A).
- D4 does not say the attempt runs off the dobby tick, as the cache trim does.
  `Bolt.Pull` waits at `pauserecord.Admit`, and the verb's network calls wait out a host outage, so an inline run can hold the prime's whole tick (interactions F-I2, bound-breaker 5, existing-paths F-B).
- D4's bound, that no code path rewrites with the switch off, holds only while the dobby is the verb's one caller.
  The switch and ownership checks sit in the dobby, and the record never says whether the verb itself checks them or whether anything else can reach it (bound-breaker 4).
- D2's cap at today keeps a future-dated commit, and every commit after it, from folding until real time passes its date plus a week.
  That contradicts the record's claim that such a commit "holds nothing back" (walkthrough W1).
- D3 does not name the ref its fast-import stream writes.
  If that ref were the board branch, the local branch would move outside D6's mover and its locks (interactions F-I3, walkthrough W2).
- D4 and the dobby criterion do not fold in the parent's trigger, the first dobby action of a new day.
  They also leave open which day boundary counts, while D2's "today" is UTC (interactions F-I4).
- PATTERN-fabric-boundary's background justifies housekeeping as no destructive primitive because it expires reflog entries only past git's defaults.
  D7's `--expire-unreachable=now` ends that, and the record does not ask for that paragraph to change (bound-breaker 6).
- No code deletes a `set-aside/` tag, so "until the tag goes" has no end without the operator (existing-paths F-E).
- The parent's added entry settled F9, but Open risks' first bullet still asks for the operator's confirmation, and Q11 still reads open in the question ledger.
