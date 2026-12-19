---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/beamcli/ownerarchive_integration_test.go:38
    summary: Running the beam's archive after the prime's over one hub copy masks the rule that a beam archives only its own pair, since an extra tag of root or r has the name the prime's archive already pushed
    fix: "Give each archive a hub copy of its own, as the base test's two subtests had. Move the setup of lines 39-56 into a local closure that copies beamHub, adds r (SkipPush) and v (OriginBranch reviewed), seeds r and v, commits v's note and the prime's owner-archive.txt, and returns the hub, its prime and its tips map. On the first copy, call archiveOwnerTips(prime, prime.WorktreeName) and assert the code origin's owner archive tags equal exactly the tags of r and root. On the second copy, call archiveOwnerTips(prime, \"b\") and assert they equal exactly the one tag of b. On both, assert the records origin holds no tag under the v prefix. Replace the comment at line 38 with one saying each archive runs over its own copy, so an extra tag of another pair shows. Unverified: that the test fails once archiveOwnerTips adds a pair of the prime to a beam's archive; the copy and the r and v adds cost a second time."
  - id: F2
    severity: BLOCKING
    class: scope
    origin: lens:code-affected-set
    location: docs/research/test-git-call-sources.md:8
    summary: The change acts on the study's template and fold recommendation for internal/pairteardown and internal/beamcli, but leaves the study's preamble outcome and its index entry unchanged, which PATTERN-research-preamble requires in the same change
    fix: "Append a clause to the yaml preamble's outcome in docs/research/test-git-call-sources.md, before its closing clause about internal/fabriccli: `loomcli-pair-beam-git-cut` built a primed pair template and folded hand-over, leftover and dobby run tests into broad flows over shared hub copies, a fall in each package's integration-test git processes from 3,452 to 2,448 in internal/pairteardown, from 2,598 to 1,855 in internal/beamcli and from 5,447 to 5,058 in internal/loomcli. Use the figures from _lym/landing/summary.md. Add the same clause to the Outcome line of the test-git-call-sources entry in docs/research/README.md (line 600). Keep status open and keep the outcome's opening word open in both, since cmd/lym/researchpreamble_test.go checks the index outcome against the report's status. Leave the rest of the report unchanged."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:5
    summary: "The goal's first change point, a per-package list of the git processes a tier1 run starts grouped by subcommand and by caller, is in neither the diff nor the change description, and no added entry drops it"
    fix: "The parent chooses one of two ways. (a) Keep the point: the fixer adds to the change description, under its table, a short list per package of the after run's git processes grouped by subcommand and by calling function, taken from the census output the record's first added entry already allowed. It is unverified that that output is still on disk; if it is not, the list needs a census call on the final commit, which the record allows only for pairteardown. (b) Drop the point: the parent rules that the listing was a means of choosing the cuts and not a deliverable, and the fixer changes nothing."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:34
    summary: "The change description says the merged beamcli dobby flow holds 7 pairs in place of 13, but the folded tests built 17: 2 at the pair anchor, 4 reached-parent, 7 land-outcome and 4 relay"
    fix: "In _lym/landing/summary.md line 34, change `7 pairs in place of 13` to `7 pairs in place of 17`."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:17
    summary: The change description says the beamcli after figure was taken before the pairteardown commits, but the beamcli commit 44b6fcb89 sits on the pairteardown commit 439897ad1, so only 578ad1e5b follows it
    fix: "Replace line 17 of _lym/landing/summary.md with: The `internal/pairteardown` commits touch no `internal/beamcli` file, so the `internal/beamcli` after figure, taken before 578ad1e5b, holds on the final commit."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: internal/beamcli/dobbypairanchor_test.go:87
    summary: The merged test's doc comment does not open with the test's name and gives only why the cases run in sequence, and the file name no longer names what the file holds since the relay test moved in
    fix: "Replace the comment at line 87 with `// TestDobbyRuns_ReadsEveryRunOfOneHubAndTheRelaysRunState drives dobby's run reads over one hub copy.` followed by `// Its cases share the hub and its marker state, so they run in sequence.` Rename internal/beamcli/dobbypairanchor_test.go to internal/beamcli/dobbyruns_test.go with git mv, and change the file header's first line to open `// dobbyruns_test.go pins`."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: internal/loomcli/finalize_queue_integration_test.go:85
    summary: The added comment on queueHubRegistration names the flows that copy it, an enumerated-consumer list that an unrelated test change makes stale
    fix: "Replace line 85 with `// Other landing tests copy it too, so its pairs are built once per test binary for each of them.`"
  - id: F8
    severity: LOW
    class: design
    origin: handler
    location: internal/loomcli/runshub_helper_test.go:19
    summary: newRunsFixture is now a one-line wrapper, and newRegisteredRunsFixture's registration parameter takes only queueHubRegistration at every call site
    fix: "Drop newRunsFixture and the registration parameter of newRegisteredRunsFixture. Rename newRegisteredRunsFixture to newRunsFixture with the signature newRunsFixture(t *testing.T, slugs ...string) *parentFixture, and copy queueHubRegistration inside it. Change the calls at finalize_queue_integration_test.go:113, landlocally_integration_test.go:127 and parentpush_integration_test.go:264 to newRunsFixture(t, slugs...). Merge the two doc comments into one stating that it copies the queue hub template, that each slug must be a run of queueRuns with its work committed, and that each run gets its pushed board entry."
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: internal/pairteardown/handover_integration_test.go:5
    summary: Four pairteardown test comments misdescribe the new fixtures
    fix: "In internal/pairteardown/handover_integration_test.go line 5, change the header to: `Each hand-over step takes its own copy of a hub whose pair is pushed and holds a code and a records commit origin lacks.` At line 74, change the doc to: `newHandOverFixture copies the primed hub, builds the fixture around its pair and registers a sleeping process under the pair's slug.` In internal/pairteardown/leftover_integration_test.go line 4, change the header to: `The orphan steps each take a copy of the primed pair hub and give its pair more local work.` At line 143, change it to: `The pair holds commits origin lacks on both sides and an uncommitted file.`"
---

# Code review, round 1

The diff changes only test files under `internal/loomcli`, `internal/pairteardown` and `internal/beamcli`.
It touches no production code and no `internal/gitrepo`, as the record's added entries ask.
Most folds keep their rules asserted on a state where they can fail, and the correctness lens drove each changed step.
Two defects block the change.
First, the owner archive test can no longer catch a beam that archives more than its own pair.
Second, the research study this change acts on is not updated.

### [BLOCKING] Owner archive test masks the beam-only rule

**Location:** `internal/beamcli/ownerarchive_integration_test.go:38`

**Issue:** `OwnerArchiveTagName(slug, tip)` depends only on the slug and the tip.
After the prime's archive has pushed the tags of `r` and `root`, a beam archive that also tagged them would push tags of the same names.
`archiveOwnerTagsOnCodeOrigin` would then still read `[b r root]`.
The base test's `ABeamArchivesOnlyItsOwnPair` ran on a fresh copy and asserted exactly `[b]`.
Its negative half, that no tag of `r` or `root` is added, is no longer checked.
The board entry's bar is that no rule is left untested.
The comment at line 38 says the beam's own tag "is told apart as the one the second archive adds", which the tag-name rule makes untrue.
Running the beam archive first would mask the prime-side negative, that `b` is not tagged, in the same way.

### [BLOCKING] Research preamble and index entry not updated

**Location:** `docs/research/test-git-call-sources.md:8`

**Issue:** The study recommends building pairs into shared templates, and it lists the tests of `internal/pairteardown` and `internal/beamcli` that this diff folds.
Its preamble `outcome` and its `docs/research/README.md` index entry record each earlier task that acted on that recommendation, with figures.
`PATTERN-research-preamble` says a change that acts on a study updates both in the same change, and the diff touches neither.

### [MEDIUM] Goal's per-package git listing absent

**Location:** `_lym/landing/summary.md:5`

**Issue:** The goal's first change bullet asks for a per-package list of tier1 git processes grouped by subcommand and by caller.
The change description gives one total per package and names three production callers in passing.
Neither added entry drops the point.
Whether the list is a deliverable or a means of choosing the cuts is the parent's call.

### [LOW] Pair count of the merged dobby flow misstated

**Location:** `_lym/landing/summary.md:34`

**Issue:** The base tests built 17 pairs for these readings: `moved` and `broken`; `teardown`, `finalizedkid`, `midrun` and `running`; seven land-outcome runs; and four relay pairs.
The merged flow builds 7: `moved`, `broken`, `ahead`, `paused`, `cancelling`, `unlanded` and `finalizedkid`.

### [LOW] Timing claim of the beamcli after figure contradicts the history

**Location:** `_lym/landing/summary.md:17`

**Issue:** `git log` shows `06b9318e0`, `439897ad1` (pairteardown), `44b6fcb89` (beamcli), `578ad1e5b` (pairteardown), in that order.
An after figure that includes the beamcli commit was taken on a tree that already holds `439897ad1`.

### [LOW] Merged dobby test's doc comment and file name

**Location:** `internal/beamcli/dobbypairanchor_test.go:87`

**Issue:** The doc comment of an exported test function opens with its name, per the Go comment rule.
This one moved out of the body unchanged.
The relay and landing tests now live in a file named for the pair-anchor reads, and `dobbyrelay_test.go` is gone.

### [LOW] Enumerated consumers in the queue hub comment

**Location:** `internal/loomcli/finalize_queue_integration_test.go:85`

**Issue:** The comment names "the landing and parent push flows" as the template's other users, a consumer list that scribe's comment rules forbid.

### [LOW] Redundant runs fixture wrapper

**Location:** `internal/loomcli/runshub_helper_test.go:19`

**Issue:** Since the runs templates were dropped, every caller passes `queueHubRegistration`.
The parameter and the wrapper both outlived the variation they served.

### [NIT] Pairteardown fixture comments

**Location:** `internal/pairteardown/handover_integration_test.go:5`

**Issue:** The handover file header says each step of each test takes its own copy, but `TestPushRun_StopsShortOfAHeldRecordsCommit` is one flow over one copy.
`newHandOverFixture`'s doc says the pair registers the sleeping process.
The leftover header calls the primed pair simply "pushed", and `TestRemoveOrphanPair`'s doc says the pair holds one local commit, where it holds code and records commits origin lacks.

## Rejected

- The correctness lens's LOW on `TestRemoveBenchPairs`' second call: its archived pair now holds nothing to archive. `RemoveBenchPairs` archives one pair at a time (`leftover.go:98-165`). Call 1 still pins that a pair with work is archived before its removal, and call 2 still pins that a refused archive keeps its pair. No data-loss path goes untested, and the test-economy rule admits no finding for a lost single case that is not critical.
- Focus check, no defect: pairteardown's run-at-Land hand-over folded into the owed-commits step. `HandOver` and `HandOverOwnedElsewhere` never branch on the batten row (`handover.go:239-333`), so the Land record shows that no special case exists.
- Focus check, no defect: in the merged dobby flow, `PairPresent` is `markerExists(pair.WorktreePath())` (`dobbyreads.go:453`). A pair that was never added therefore reads like the base test's removed one. `ReachedParent` is read only for a paused batten state, so the pairless `running` run still reads false for the reason the name gives.
- Focus check, no defect: the loomcli flows copy the queue hub. Its prime branch is pushed and each pair carries `parentFixture.work`'s commit. No step reads the hub's pair count, and no `addRun` slug collides with a run of `queueRuns`.
