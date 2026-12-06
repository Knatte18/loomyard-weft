---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/03-creel-program-held-questions.md#Intent
    summary: "Cards 3, 4 and 10 grow three Go files that already sit exactly at their PATTERN-file-length ratchet entries (internal/creelengine/verbs.go 1599, internal/creelengine/fold.go 1004, internal/beamcli/dobbydeps.go 1481 in cmd/lym/filelength_test.go), and no card moves code out or names where the growth goes, so the landing's file-length guard fails"
    fix: "Card 3: add a **Move:** group listing `internal/creelengine#Store.Forward` (verbs.go, about 45 lines with its comment), `internal/creelengine#LogEntry` and `internal/creelengine#LogEntry.TypesInject` (fold.go, about 58 lines), and add `cmd/lym#fileLengthRatchet` to **Edit:**. Its Intent names the destination: one new file in internal/creelengine for those moved symbols. It also says that Store.SettleUnanswered goes in a new or other file and not in verbs.go, and that card 3 sets verbs.go's ratchet entry to that file's final count. Card 4: add `cmd/lym#fileLengthRatchet` to **Edit:**. Its Intent puts Store.MarkHeld, Store.SetFallbackAfter and Store.fallBackLocked outside verbs.go and fold.go, and has card 4 set fold.go's entry to its final count, since card 4 is the last card to touch fold.go. Card 10: add a **Move:** group listing `internal/beamcli#hubPushSummary`, `internal/beamcli#refusedPushWayForward` and `internal/beamcli#recordNamesTarget` (dobbydeps.go, about 80 lines). Add `cmd/lym#fileLengthRatchet` to **Edit:**. Its Intent puts dobbyAutonomy, handRunLine and handDobbyLine in a new beamcli file, names the destination file of the moved functions, and sets dobbydeps.go's entry to its final count. Card 6's Intent states that internal/creelcli/cli.go (980 lines) stays at or under the 1000-line cap after the parentReceiver and postCmd change, and otherwise puts the new code in another file. These target changes pass `lym loom validate-plan --overlay` together with F2, F5, F6, F7 and F10. Unverified: that each move offsets its card's growth, since the cards give no line estimate per file."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/10-dobby-autonomy-wiring.md#Intent
    summary: "Card 10 wraps Deps.Notice as kind landing. That seam also carries orphan-pair notices (dobbyengine/orphan.go:136,140), push summaries (pushsummary.go:124,161), the Slack reach warning (knockoff.go:787), the owned line (owned.go:71), pass lines (passes.go:638) and the describe line (describe.go:203). So each of them reaches the orch as an [autonomy] landing mail under the landing fragment's rules."
    fix: "Card 7: in **Create:**, replace `plan:internal/autonomyengine#KindLanding` with `plan:internal/autonomyengine#KindNotice` -> `const KindNotice Kind = \"notice\"`, `contracts/stencils/autonomy/autonomy-kind-landing.md` with `contracts/stencils/autonomy/autonomy-kind-notice.md`, and `plan:contracts/stencils#AutonomyKindLanding` with `plan:contracts/stencils#AutonomyKindNotice` -> `var AutonomyKindNotice []byte`. Its Intent says a notice is any line the dobby posts through Deps.Notice (landing lines, orphan notices, push summaries, the Slack reach warning and the like), and that rowOf maps it to no row, so it goes as information. Card 10: wrap `Notice` as kind notice, not landing. Card 9: wherever it names the landing kind, name the notice kind instead."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/05-orchroute-run-post-rule.md#Intent
    summary: "RunPostReceiver returns an error, and card 5 says only what a failed level, dobby-lock or tick-record read answers. It leaves open what a failed fabricengine.PrimeName, ReadOriginFor, hubgeom.ParentOf (hubgeom/parentof.go:42-60) or hubgeom.DobbyGeometry (hubgeom/dobbygeom.go:32-36, a beam with no directory here) answers. Card 6 calls the rule on every tagged notice and every --parent post, so a post that goes out today can fail, against D3's Bound that a broken module never blocks a run's post."
    fix: "Card 5's Intent: state that a failure of PrimeName, ReadOriginFor, ParentOf or DobbyGeometry answers `orch` unchanged with one Debug log line and never an error, as a failed level, lock or tick-record read does. Then RunPostReceiver returns an error only for what card 6's callers already fail on today, or it drops the error result, with card 6's call sites changed to match. Add one row to TestRunPostReceiver: a run whose parent beam has no worktree directory here resolves to the orch with no fallback."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/09-autonomy-module.md#Intent
    summary: "Card 9's relay drops a reply 'when creel refuses the reply because the original is settled, its asker is gone or the module no longer holds it'. But Store.ReplyWith (creelengine/verbs.go:332-356) refuses only an id no longer in the pool and a sender that is not the holder. It never refuses an original that is already settled unanswered or replied, so the relay would still answer such an original."
    fix: "Card 9's Intent, under relay: before Reply, relay reads `Log` filtered by the original's id. When the log shows the original settled unanswered, replied or ended unread, relay drops the reply with one log line and a hub event and removes the entry. Creel's 'not yours to reply to' refusal, which a move to the orch causes, is dropped the same way. Any other failure still ends the read handler with its error."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/03-creel-program-held-questions.md#Edit
    summary: "Card 3 widens isOpenQuestion, which makes two doc comments in internal/creelengine/verbs.go false: Store.AwaitsReply ('A question a program holds is never chased, so it is not counted') and Store.OpenQuestions ('A question a program holds is not listed'). Card 3 lists neither symbol."
    fix: "Card 3: add `internal/creelengine#Store.AwaitsReply` and `internal/creelengine#Store.OpenQuestions` to **Edit:**. Its Intent says each comment now counts or lists a question a program holds when the question carries a Fallback, and still leaves out every other question a program holds."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/03-creel-program-held-questions.md#Edit
    summary: "Store.SettleUnanswered settles through settleUnansweredLocked with the reason holder-settled. noticeUnansweredLocked (creelengine/chase.go) special-cases only UnansweredHolderGone, so the asker's notice would read 'was read and chased 0 times with no reply' for a module settle."
    fix: "Card 3: add `internal/creelengine#Store.noticeUnansweredLocked` to **Edit:**. Its Intent gives the holder-settled reason its own why text, such as 'was settled unanswered by its holder'. TestStore_SettleUnanswered checks that this text is in the asker's notice."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/10-dobby-autonomy-wiring.md#Edit
    summary: "Card 10 wraps GateHolds.Post, but its list of seam comments to rewrite leaves out GateHoldDeps.Post. That comment (dobbyengine/gatehold.go:58) still says it posts to the nearest live orch. The card also lists internal/dobbyengine/doc.go under Uses only, although that doc describes Deps.Notice and Triage.Post posting straight to the orch."
    fix: "Card 10: add `internal/dobbyengine#GateHoldDeps` and `internal/dobbyengine/doc.go` to **Edit:**, and remove `internal/dobbyengine/doc.go` from **Uses:**. The Intent's list of rewritten seam comments gains GateHoldDeps.Post. It also says doc.go's passages on Deps.Notice, Triage.Post and the knock-off's Orch say that the hub wiring hands the line to the autonomy module."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/10-dobby-autonomy-wiring.md#Intent
    summary: "Card 10 tags the run-watch and chase posts with their run. Two comments it leaves untouched then become false: the RunWatch.Post comment in hubDobbyDepsStarting ('Untagged, ... a run's teardown drops none') and the knock-off Orch comment in knockOffDeps ('Untagged, so no run notice replaces an unread chase line')."
    fix: "Card 10's Intent: the comment above RunWatch.Post in hubDobbyDepsStarting and the one above Orch in knockOffDeps each say that the post carries its run's tag and no topic. So no notice replaces an unread one, and the run's teardown drops it unread."
  - id: F9
    severity: LOW
    class: design
    origin: lens:affected-set
    location: _lym/plan/10-dobby-autonomy-wiring.md#Intent
    summary: "At none, Hand sends a dobby line Direct through orchcli's postNotice, which card 6 makes apply the rule to any post with a run tag. The rule reads the level again through hubgeom.AutonomyQuietly, so a level change between Hand's read and the rule's read routes the dobby's own line into its module's mailbox as a run-post item. Neither card states this path."
    fix: "Card 10's Intent states this path and accepts it: a level that changes between Hand's read and the rule's read can route a Direct line to the module, which forwards it as a run post under the new level. The orch still receives it once, and nothing is settled without the instruction of the item's row."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/02-autonomy-tick-record.md#Extends
    summary: "Card 2 lists pattern/PATTERN-lym-files.md under Extends, but adding the tick record, relay record and forward files to that file's cache list rewrites the list sentence that ends 'and the hub's session history of finished agent sessions.' (pattern/PATTERN-lym-files.md:22-28). Extends is only for adding without changing what is already there."
    fix: "Card 2: move `pattern/PATTERN-lym-files.md` from **Extends:** to **Edit:**. The card's ImpactSummary already covers it."
  - id: F11
    severity: NIT
    class: design
    origin: lens:guard-reach
    location: _lym/plan/09-autonomy-module.md#Intent
    summary: "In Tick step 1, a CREEL notice 'runs step 2 this tick'. Step 2 already runs on every tick, so the branch adds nothing beyond its log line."
    fix: "Card 9's Intent, Tick step 1: a message from creel's CREEL program is logged and adds no item. Drop 'and runs step 2 this tick'."
---

### [BLOCKING] Ratcheted files grow with no move or cut

**Location:** `_lym/plan/03-creel-program-held-questions.md`, with cards 4, 6 and 10
**Issue:** `cmd/lym/filelength_test.go` holds `internal/creelengine/verbs.go` at 1599, `internal/creelengine/fold.go` at 1004 and `internal/beamcli/dobbydeps.go` at 1481, and each file is at its entry today.
Card 3 adds to `PostTags` and `Store.storePost` in verbs.go, and to `Message`, `applyPosted`, `applyCarried` and `carryRecords` in fold.go.
Card 4 adds `Message.Marked`, two events in `pool.apply` and a field in `carryRecords`, all in fold.go.
Card 10 adds the seam wrapping in `hubDobbyDepsStarting` and `knockOffDeps`, in dobbydeps.go.
`PATTERN-file-length` lets a listed file only shrink, and the guard's `ListedGrew` row fails any growth, so the landing gate fails.
`internal/creelcli/cli.go` is at 980 lines, and card 6 grows it toward the cap.
The proposed moves and ratchet edits pass `lym loom validate-plan --overlay`.

### [MEDIUM] Every Deps.Notice line is labelled a landing

**Location:** `_lym/plan/10-dobby-autonomy-wiring.md`
**Issue:** `Deps.Notice` carries orphan notices, push summaries, the Slack reach warning, the owned and pass lines and the describe line as well as the landing lines (`land.go:88`, `landnotice.go:190`).
Card 10 hands them all to the module as kind landing.
So the orch gets `[autonomy] landing` mails under the landing fragment's rules for lines that have nothing to do with a landing.

### [MEDIUM] RunPostReceiver can turn a geometry read failure into a failed post

**Location:** `_lym/plan/05-orchroute-run-post-rule.md`
**Issue:** The rule's steps 2, 3 and 5 call `fabricengine.PrimeName`, `ReadOriginFor`, `hubgeom.ParentOf` and `hubgeom.DobbyGeometry`, and each of them can fail: an unreadable origin record, a board read, or a beam with no directory on this machine.
Card 5 says only what a failed level, lock or tick-record read answers, while the signature returns an error.
Card 6 puts the rule on every run notice and `--parent` post, so a post that succeeds today could fail.
D3's Bound says a broken module never blocks a run's post.

### [LOW] The relay's drop rests on refusals creel does not make

**Location:** `_lym/plan/09-autonomy-module.md`
**Issue:** `Store.ReplyWith` refuses only an id no longer in the pool and a sender that is not the holder.
It does not refuse an original that is already settled unanswered or replied.
So a reply the orch sends after the module settled the original unanswered would still reach the asker, and card 9 expects creel to refuse it.

### [LOW] AwaitsReply and OpenQuestions doc comments go stale

**Location:** `_lym/plan/03-creel-program-held-questions.md`
**Issue:** Both comments say a question a program holds is not counted or listed.
Card 3 changes exactly that for a question that carries a `Fallback`, and leaves both comments as they are.

### [LOW] The holder-settled reason gets the chase wording in the asker's notice

**Location:** `_lym/plan/03-creel-program-held-questions.md`
**Issue:** `noticeUnansweredLocked` builds its why text for `holder-gone` and otherwise says the message "was read and chased N times with no reply".
A module settle with the new reason would tell the asker its question was chased 0 times, which is false.

### [LOW] GateHoldDeps and dobbyengine/doc.go keep the old destination

**Location:** `_lym/plan/10-dobby-autonomy-wiring.md`
**Issue:** Card 10 wraps `GateHolds.Post` but rewrites seven seam comments without `GateHoldDeps.Post`.
It also lists `dobbyengine/doc.go` as a Uses ref, although that doc says `Deps.Notice` and `Triage.Post` post to the orch.

### [LOW] Two untagged-post comments become false

**Location:** `_lym/plan/10-dobby-autonomy-wiring.md`
**Issue:** Card 10 adds `PostTags{Run: slug}` to the run-watch and knock-off posts.
The comments above both posts say they are untagged, and one of them says a run's teardown drops none of them.

### [LOW] The double route of a Direct dobby line is not stated

**Location:** `_lym/plan/10-dobby-autonomy-wiring.md`
**Issue:** A Direct post at `none` still passes through card 6's rule, which reads the level again.
When the two reads differ, the dobby's own line comes back to its module as a run post.
The outcome is harmless, but no card says that this path exists or that it is accepted.

### [LOW] Extends on a list the card rewrites

**Location:** `_lym/plan/02-autonomy-tick-record.md`
**Issue:** Card 2 adds the module's tick record, relay record and forward files to the cache list in `PATTERN-lym-files.md`, which is one running sentence.
Adding to it rewrites that sentence's existing lines, which Extends does not cover.

### [NIT] The CREEL notice branch's step-2 trigger is a no-op

**Location:** `_lym/plan/09-autonomy-module.md`
**Issue:** Step 2 runs on every tick, so a notice that "runs step 2 this tick" changes nothing.

## Rejected

- guard-reach's claim that `relay` can relay the orch's answer twice after a fallback move: `ReplyWith` refuses a sender that is not the holder (`original.Holder != sender.Name`, creelengine/verbs.go:343), so a moved original refuses the module's reply. The narrower defect is kept as F4.
- Handler check of the focus's import-cycle claim: `go list -deps` shows that none of dobbyengine, creelengine, hubevents, stencilstore, state, lymdirs, agentname, stopclass, hubgeom, fabricengine, lock or lymcwd reaches orchroute, creelcli, orchcli, autonomyengine or beamcli. The Shared Decision holds.
- Handler check of fidelity: D1's lym-settle event per action (card 9), every Post seam named in the entry (card 10), including the piecer's lines, which go through `KnockOff.Orch` and `RunNotices.Post` (dobbyengine/piecer.go:585-593), and the triage agent's lines, which go through `Triage.Post` (triageagent.go:395,464), D3's `PostTags.Run` on every NotifyAsker and NotifyFrom caller (card 6), and beamcli's two empty-tag NotifyRunFrom sites (card 10) are all carried. Both `Added after Discussion` entries license cards 9 and 10's test location and tier. No Decision step goes uncarried.
- Handler check of card order: every `plan:` Uses ref names a symbol an earlier card creates; no card depends on a later one.
- Handler check of test economy: the tier0 estimates sum to about 1.4 seconds against the 60-second budget, and each new test covers a behaviour no existing creelengine, orchroute or beamcli test reaches.
