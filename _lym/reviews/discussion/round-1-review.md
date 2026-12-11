---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:139
    summary: "D6 reads the last-held tip through the existing tracking-reflog read, which stops at the newest 'update by push' entry; on the machine that pushed the squash, D5 step 4's leased push writes that entry at the new tip S, so the read returns only S, the local head (the read tip T) does not descend from it, and D5 step 5's own realign falls to today's diverged path, local commit included"
    fix: "In D6's first bullet, replace 'The existing tracking-reflog read in internal/fabricengine/originreconcile.go reads it' with a source that survives a push entry: for the Bolt, the verdict reads every value of the tracking ref's reflog (gitrepo.Repo.Reflog, not the truncation fabriccore.TrackingValues applies at gitrepo.PushReflogSubject) and takes the newest value the local head descends from, so the rewriter finds T, the fetch entry before its own push of S. State that evidence in the bullet: UpdateRemoteBranchLeased calls recordLandedPush, which moves the tracking ref with update-ref -m 'update by push' (internal/gitrepo/push.go:430, internal/gitrepo/pushdestination.go:146), and TrackingValues breaks at that subject (internal/fabriccore/rewrite.go:43). Add to the D6 tier0 verdict table a row 'the squashing machine's own realign after its push entry', and to the tier1 flow test's outcomes that the first clone ends level with origin's new tip."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:161
    summary: "D7 expires the reflogs of the board branch, its tracking ref and the Bolt worktree's HEAD, but refs/remotes/origin/HEAD keeps its own reflog of the same moves (20,036 entries in the live store, the same count as origin/main), so the old history stays reachable and the tier1 outcome 'no old commit is reachable from any ref or reflog' fails; D7 also states no bound on which entries it drops"
    fix: "In D7, name refs/remotes/origin/HEAD's reflog beside the three, or expire by reachability across every reflog of the store (git reflog expire --expire-unreachable=now --all), and state the bound: it drops only entries no longer reachable from their ref's current tip, so the entry naming each ref's current tip stays for the next squash's D6 read, and a local commit the replay could not place stays under its set-aside/ tag. Pin it with the observed result: in the live store 'git -C loomyard-weft reflog show refs/remotes/origin/HEAD | wc -l' printed 20036, as for refs/remotes/origin/main."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:195
    summary: "The Constraint that a full gc first moves unreachable packed objects into a cruft pack and a later full gc prunes them is stated bare and is wrong in the common case: with gc.pruneExpire=1.day.ago on git 2.53.0, one full gc pruned unreachable objects held in a pack over a day old, and only objects in a pack written within the day went to a cruft pack; Open risks line 219's 'it takes two full gcs to prune' rests on it"
    fix: "Replace the second sentence of the Constraint at line 195 with the observed result and its pin: git-gc(1) documents --cruft as on by default; in a throwaway repository with git 2.53.0, after git reflog expire --expire-unreachable=now --all, git -c gc.pruneExpire=1.day.ago gc pruned an unreachable commit whose pack was older than a day (git cat-file -t failed) and kept one whose pack was fresh in a cruft pack (a .mtimes file appeared). Rewrite Open risks line 219 to say the objects go at the first full gc once the pack that holds them is over a day old, not after two full gcs."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:164
    summary: "D7 leaves pruning to housekeeping's compaction, but housekeepStores runs only from pair teardown (SeamPairHandOver in internal/fabricengine/runners.go:652-658), so a machine that removes no pair never prunes the folded history; the record is silent on that machine"
    fix: "In D7, state the bound: the old objects leave a machine's store only at a pair removal's compaction, so a machine that removes no pair keeps them until it does; add that case to the Open risks gc line beside the always-live-pair case. If the run must reclaim space on every machine, D7 instead names a trigger that reaches every machine, still running gc only from internal/fabricengine/housekeeping.go per PATTERN-fabric-boundary."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:115
    summary: "D5 step 2 goes on only when the local board branch and origin's name the same commit, but step 1's Bolt push pulls nothing when nothing is owed and a fetch moves only the tracking ref, so a prime Bolt trailing origin by another machine's write aborts every attempt and the squash may never run on a busy multi-machine hub"
    fix: "In D5 step 1, run the existing Bolt pull (fabricengine.Bolt.Pull) after the owed push, so a Bolt only behind is fast-forwarded before step 2 compares; step 2 then aborts only on a Bolt that stays diverged after the pull, which D4 retries."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:82
    summary: "D3's checks before the push compare only the new tip's tree and the trees of the commits after the cutoff, so a grouping bug that gives a folded commit the wrong tree, or a rebuild that alters the message, author or dates D6's twin match reads, passes the check and is force-pushed, against D3's rationale that the rewrite is lossless for each kept day's end state"
    fix: "Extend D3's verification paragraph: each folded commit's tree equals the tree of its group's last commit in the read chain, and each commit after the cutoff carries the same message, author and dates as its read counterpart, besides its tree; a mismatch aborts and pushes nothing, as today."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:151
    summary: "D6 rests on the Bolt's tracking ref keeping a reflog without stating that fact or its evidence, and its 'Until then, nothing expires the reflog entry the verdict reads' is false: housekeeping's full gc expires reflog entries at git's defaults, and once a forced fetch moves the tracking ref the last-held entry is unreachable from its tip and goes after gc.reflogExpireUnreachable's default 30 days"
    fix: "In D6, add the fact with its evidence: the stores are non-bare clones (gitrepo.Repo.Clone passes no --bare), so core.logAllRefUpdates defaults to true; the live Bolt store reads core.bare=false and core.logAllRefUpdates=true, and refs/remotes/origin/main's reflog held 20,036 entries back to 2026-11-11. Replace the 'Until then' sentence with the bound: the entry survives until a full gc 30 days after the fetch that moved past it, so a Bolt that first runs D6 later than that keeps today's diverged path."
  - id: F8
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:146
    summary: "A Bolt with no local commits whose last-held tip lies inside the week has a twin on origin and an unfolded day, so D6 sends it to the replay of zero commits rather than the move; the move applies only once the tip's day is folded, and the acceptance row 'a squash with none, moved' then pins the rare case and not the common one"
    fix: "In D6's fourth bullet, make the move cover a local head that is the last-held tip when origin's chain holds its twin or has folded its effective day, and limit the third bullet's replay to a Bolt with local commits after the last-held tip. In the D6 acceptance row, name both move cases: twin with nothing local, and folded day with nothing local."
  - id: F9
    severity: MEDIUM
    class: decision
    origin: handler
    location: _lym/discussion/decision-record.md:214
    summary: "The board entry says 'A force-push of weft is data risk; the design needs a Discussion with the operator.', and this Discussion ran autonomously while narrowing weft to the board branch and replacing 'never by hand' with a default-off switch the operator turns on; only the run's parent can settle whether this design goes on without the operator"
    fix: "For the run's parent: choose to confirm the design with the operator before the run goes on, or accept the autonomous design behind the default-off fabric.bolt_squash switch, recording the call with lym loom decision add. Once that entry stands, the writer drops Open risks line 214's first bullet and closes Q11 in support-log.md."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:69
    summary: "D2 claims the folded prefix keeps its commit ids from one squash to the next, but D2 and D3 name only the tree, author and dates each rebuilt commit takes, not its committer name and email, and a fast-import stream must name a committer; one taken from the machine's identity changes every folded id when another machine squashes. The stream's tree reuse is also left unpinned beyond the 8,000-commit timing"
    fix: "In D2's group-commit bullet and D3's re-parenting sentence, add that each rebuilt commit takes its committer name, email and date from the source commit, as well as its author. In the rebuild-speed Constraint, record the stream shape that reuses a tree, 'M 040000 <tree> \"\"' as the commit's only file command, with its observed result: a fast-import probe with git 2.53.0 gave the commit the named tree unchanged."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:146
    summary: "D6's folded-day move does not say how a 'Lym-Bolt-Squash: baseline' trailer, which names no day, counts as folding the last-held tip's effective day, nor where the verdict gets that day, which D2's raise rule derives from the whole chain before the tip"
    fix: "In D6's fourth bullet, state that the baseline folds every effective day up to its own, and that the verdict reads the last-held tip's effective day from the read chain by D2's rule, as a snapshot field the engine fills."
  - id: F12
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:100
    summary: "D4 retries any outcome but a pushed squash or nothing to fold at most hourly, every day, with no bound for a Bolt that stays diverged from origin, and D8 writes one event line per attempt, so a stuck prime writes about 24 identical lines a day"
    fix: "In D8, have the dobby record an attempt's line only when its outcome differs from the previous attempt's outcome on the same day, and state that bound; D4's hourly retry stays."
  - id: F13
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:242
    summary: "The dobby acceptance criterion names its tier only as 'the lowest tier that fits', leaving the tier for the reviewer to infer, while the discussion spec asks each added test's criterion to name its tier"
    fix: "In the dobby criterion, replace 'at the lowest tier that fits' with 'a tier0 test in internal/dobbyengine', driving the job through the dobby's Deps seams with the fabric verb and the event write stood in, as the existing cache-trim tests there do at tier0."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:220
    summary: "Open risks line 220 says origin and every new clone are rid of the old objects at once, contradicting Scope line 40, which leaves the host's gc out, and the board entry's 'The remote frees space only after the host's own garbage collection.'"
    fix: "In Open risks line 220, replace 'though origin and every new clone are rid of them at once' with 'though every new clone is rid of them at once, and origin keeps them until the host's own garbage collection'."
  - id: F15
    severity: NIT
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:189
    summary: "The Constraint's last sentence, the git count-objects -vH figures of 316.39 MiB packed and 225.16 MiB loose, carries no requirement the plan writer acts on; it is measurement narrative"
    fix: "Move the sentence 'git count-objects -vH showed a 316.39 MiB pack and 225.16 MiB loose.' from the first Constraint to support-log.md's Turn 3; the pack-objects figures that D1 and D9 rest on stay."
---

### [BLOCKING] The squashing machine finds no last-held tip after its own push

**Location:** `_lym/discussion/decision-record.md:139`

**Issue:** All four lenses found this.
`trackingReflog` passes the tracking ref's reflog to `fabriccore.TrackingValues`, which walks newest first and stops at the first `update by push` entry (`internal/fabriccore/rewrite.go:36-48`).
D5 step 4's `UpdateRemoteBranchLeased` calls `recordLandedPush`, and `moveTrackingRef` moves the tracking ref to the new tip under that subject (`internal/gitrepo/push.go:430`, `internal/gitrepo/pushdestination.go:146`).
So on the rewriting machine the read yields only S, and the read tip T does not descend from it.
D6 then has no last-held tip, and D5 step 5 runs today's path, which is not the realign D5 promises.
D5's "no loss" claim for a commit made between steps 2 and 5 fails on that machine too.

### [MEDIUM] D7 misses origin/HEAD's reflog and states no expiry bound

**Location:** `_lym/discussion/decision-record.md:161`

**Issue:** In the live store, `refs/remotes/origin/HEAD` holds 20,036 reflog entries, as many as `origin/main`.
The existing-paths fork reproduced in a throwaway clone that this reflog still reaches the old commit after the three named reflogs are expired.
The record never says which entries the expiry drops, so it can drop the entry the next squash's D6 read needs.

### [MEDIUM] The cruft-pack claim is unpinned and wrong in the common case

**Location:** `_lym/discussion/decision-record.md:195`

**Issue:** I probed this in throwaway repositories with git 2.53.0 and `gc.pruneExpire=1.day.ago`.
When the pack holding the unreachable commit was over a day old, the first full gc pruned it.
When the pack was fresh, the commit stayed in a cruft pack.
The record states the two-gc rule without a result or a pin, and Open risks repeats it.

### [MEDIUM] Housekeeping prunes only on machines that remove pairs

**Location:** `_lym/discussion/decision-record.md:164`

**Issue:** The only production caller of `housekeepStores` is `SeamPairHandOver` (`internal/fabricengine/runners.go:652-658`).
A machine with a Bolt that never removes a pair never runs the compaction D7 relies on.

### [MEDIUM] D5 step 2 aborts on a Bolt that only trails origin

**Location:** `_lym/discussion/decision-record.md:115`

**Issue:** When nothing is owed, step 1 pushes nothing and pulls nothing, and the fetch moves only the tracking ref.
After any other machine's board write, the local branch trails origin, and step 2 aborts.

### [MEDIUM] D3's verification skips the folded commits and the twin fields

**Location:** `_lym/discussion/decision-record.md:82`

**Issue:** The check covers the tip tree and the post-cutoff trees only.
A folded commit with the wrong tree, or a post-cutoff commit with an altered message, author or date, passes it.
The rationale's "lossless for each kept day's end state" depends on the folded trees.
D6's twin match depends on those fields.

### [MEDIUM] D6's reflog fact is unpinned and its "nothing expires" claim is false

**Location:** `_lym/discussion/decision-record.md:151`

**Issue:** The live store reads `core.bare=false` and `core.logAllRefUpdates=true`, and `origin/main`'s reflog reaches back to 2026-11-11.
So the fact D6 rests on holds, but the record does not state it.
Housekeeping's full gc expires unreachable reflog entries after git's default 30 days.
After a forced fetch, that includes the last-held entry.

### [MEDIUM] The common no-local-commit case goes to an empty replay, not the move

**Location:** `_lym/discussion/decision-record.md:146`

**Issue:** The move applies only to a folded day, so a Bolt that holds nothing local and fetched within the week takes the twin branch and replays zero commits.
Today's Bolt pull answers "no local commits" with a fast-forward, not a replay (`internal/fabriccore/boltpull.go:93-100`).
The record does not say what an empty replay does.

### [MEDIUM] Operator Discussion the entry asks for has not happened

**Location:** `_lym/discussion/decision-record.md:214`

**Issue:** The entry asks for an operator Discussion before a force-push of weft.
No `Decision for weft-history-squash:` note answers it (support-log Turn 1).
Whether to go on without the operator is a call for the parent, not the writer, so this finding is class `decision`.

### [LOW] Committer identity and the tree-reuse stream are unpinned

**Location:** `_lym/discussion/decision-record.md:69`

**Issue:** The commit-id stability claim needs the committer fields fixed, and the record never says where they come from.
The walkthrough fork and I each confirmed that `M 040000 <tree> ""` reuses the root tree, but the record does not record that shape.

### [LOW] The baseline's day coverage is undefined for the move

**Location:** `_lym/discussion/decision-record.md:146`

**Issue:** A chain whose only folded commit is the baseline carries no day trailer.
So "has folded that tip's effective day" has no stated meaning for an absent Bolt meeting the first squash.

### [LOW] Unbounded hourly retries each write an event line

**Location:** `_lym/discussion/decision-record.md:100`

**Issue:** A prime Bolt that stays diverged fails every attempt, and D8 records each one.

### [LOW] The dobby test's tier is left to infer

**Location:** `_lym/discussion/decision-record.md:242`

**Issue:** The criterion says "at the lowest tier that fits", but the spec asks each criterion to name its test's tier.
Every existing `internal/dobbyengine` test is tier0.

### [LOW] Origin is not rid of the objects at once

**Location:** `_lym/discussion/decision-record.md:220`

**Issue:** Origin keeps the objects until the host's own gc, as Scope and the board entry both say.

### [NIT] Loose-object figures are narrative in Constraints

**Location:** `_lym/discussion/decision-record.md:189`

**Issue:** No decision rests on the `count-objects` figures, so the plan writer loses nothing when they move to the support log.

## Rejected

- Walkthrough's note that D3 needs an explicit `author` line: the fork itself judged it not a defect, and F10's fix covers the committer and author fields.
- The focus question whether the tier1 flow test is per-case tests: it is one broad flow test with a list of outcomes, which the rubric accepts.
- Open risks' third line, on machines running a lym without D6: it names a risk that remains after D4's switch, and no added entry or board note answers it.
  It is not a restatement to drop.
