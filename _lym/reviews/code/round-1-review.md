---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/fabriccore/taskbranchdiscard.go:107
    summary: "Discarding a task branch pushes an archive tag of its local code tip to origin with no secret-file check, so cancelling a run whose push was refused publishes the secret file."
    fix: "Keep an unpublishable code tip off origin in both archive-tag flows. (1) In internal/fabriccore/taskbranchdiscard.go add a field to DiscardFacts, such as LocalTipWithheld, saying that a push of LocalTip would publish a secret file. In DiscardOriginRule, when it is set, leave LocalTip out of tips: use only OriginTip when that is not empty, and return an empty Answer when both leave nothing. The local tag DiscardRule already made keeps the commits on this machine, and the tag of OriginTip still covers the delete on origin. (2) Fill the field in discardRead.readOrigin (internal/fabricengine/taskbranchdiscard.go) after origin's branch is fetched, for a LocalTip that is not empty, from holdsPublishableCommit(repo, repoDir, LocalTip) in internal/fabricengine/secretfiles.go; set it on every path that finds an origin remote, the early return for an absent origin branch included. (3) OwedTagPushes (internal/fabriccore/teardownchild.go:145) pushes leftover code tags the same way: in teardownRun.readLocalSides (internal/fabricengine/remoteteardown.go:243) drop from facts.Code.LocalTags each tag whose commit holdsPublishableCommit rejects; how a tag resolves to its commit there is unverified. Add a row to the DiscardOriginRule table in internal/fabriccore/taskbranchdiscard_test.go for a withheld local tip with and without an origin tip. Name both flows in the bullet the diff added to pattern/PATTERN-fabric-boundary.md and in the change description."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccore/secretpush.go:31
    summary: "The new push refusal names the config key as fabric.yaml's secret_paths instead of fabric.secret_paths rendered through configengine.KeyName, which PATTERN-config-key-names requires."
    fix: "In SecretFileError change the text \"or fabric.yaml's %s adds\" to \"or %s adds\", and say in its doc comment that key is the key's full name. fabriccore may not import configengine, so the engine passes the full name: in internal/fabricengine/secretfiles.go replace the three uses of SecretPathsKey, in refuseSecretFiles, holdsPublishableCommit and readUnpushed, with configengine.KeyName(\"fabric\", SecretPathsKey) and import internal/configengine there. Pass \"fabric.secret_paths\" as the key in the SecretFileIsRefusedBeforeThePush row of internal/fabriccore/pushside_test.go. Leave the older commit refusal in commit.go as it is."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/ownerarchive.go:133
    summary: "A code tip with a secret file, or an uncommitted secret file in the worktree, fails the owner archive and so stops the whole hand-over on every attempt, although the change description says the hand-over leaves such a tip out."
    fix: "In archiveOwnerTip, when refuseSecretFiles returns an error wrapping ErrSecretFile for the code side, still make the local tag with createTagAt, skip pushArchiveTag, log a warning naming the tag, the worktree and the refusal, and return no tag and no error; return any other error as now. The records archive, the notice and the hand-over mark then follow, and RemoveOrphanPair and RemoveBenchPairs go on with the tip kept under the local tag. This also settles the uncommitted file that CommitUncommitted commits off the tip, for which the way forward about rewriting commits cannot work. Make the hand-over notice name the withheld tag: carry it on the outcome's Produced facts and word it in handOverNoticeLine (internal/fabriccore/handover.go), since that line otherwise reads that the local tips are archived with nothing said of the withheld one. HandOverOwnedElsewhere (internal/pairteardown/handover.go) also returns the pair's refused push from pushOwedRunCommits before it reaches HandOver: let an error wrapping fabricengine.ErrSecretFile pass there. Unverified: that RemovePair with Local and Force accepts a pair whose code tip only a local tag holds. Update the doc comments of archiveOwnerTip and ArchiveOwnerTips, and extend TestHandOverOwnedElsewhere in internal/pairteardown/handover_integration_test.go with a secret file in the pair's code commits, asserting that origin gets no tag of it and that the hand-over finishes."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/prepush.go:312
    summary: "A push refused over a secret file while a pause of the hub covers the run adds no pause of the run, so the run goes on unpaused once the hub's pause lifts, and the standing refusal keeps the pusher from ever refusing again."
    fix: "Give prePushCheck a second seam for this stop, such as pauseRun, that pauses the run unless a live entry of the run's own scope stands. In prePushCheckOf build it by reading the pause record at hubgeom.PauseGeometry(location).RecordPath with pauserecord.Read, returning (false, nil) when a Live entry has Scope equal to the slug, and otherwise calling tendercli.PausePair(location, slug, reason); tenderengine.Pause adds a slug entry beside a hub entry, since it looks for an entry of the same scope only. Call it from pauseOnSecretFile in place of c.pause, and leave c.pause as it is for every other stop. Set the seam in the checks that prepush_test.go and pusher_test.go build, which today record the pause through pause."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/fabriccore/handover.go:236
    summary: "The owner archive tag of the parent's code tip in a hand-over is pushed unchecked, so a secret file added in the parent's merge commit reaches origin, although the change description says an owner archive tag of the code side is refused."
    fix: "Add a field to ParentAheadFacts, such as Withheld, saying that a push of Tip would publish a secret file. Set it in readParentAhead (internal/fabricengine/handover.go) once Ahead is read and not empty, from holdsPublishableCommit(parent, parentDir, facts.Tip). In handOverParent return an empty Answer when it is set, which leaves the parent branch alone. Skipping only the tag's push would not do, since resetKeepUnderArchive refuses a reset whose tag is not on origin. Add a row to the hand-over table in internal/fabriccore; the name of that test is unverified."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/pushclassified.go:363
    summary: "A retried push sends the commit checked before the first attempt even when the branch was amended or rebased meanwhile, which puts an abandoned commit on origin and makes the next push diverge."
    fix: "In repushOverOriginContained, for a code side with an empty ceiling, read the branch's tip again with j.repo.CurrentSHA after the fetch, run refuseSecretFiles(j.repo, j.path, tip) on it, return its error, and set j.facts.CheckedTip to that tip before pushCheckout. The commit sent is then the current one and is still checked. The transport retry in stepPush (internal/fabriccore/pushside.go) resends the push action with the first tip too; closing that one needs FieldPushSide read again before the retry, so either do that or say in SendLimit's doc comment that a transport retry sends the tip first checked."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/prepush.go:354
    summary: "A rescue refused over a secret file whose pause also fails posts a notice on every pusher attempt, since it passes no once-per-divergence guard."
    fix: "In pauseOnSecretFile, post the notice of a failed pause only when c.rescueFailureNoticed is nil or c.rescueFailureNoticed(err.Error()) reports false. Keep the notice of a pause that was made as it is."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-owner-machine.md:28
    summary: "This background still says that a run whose tips go to rescue branches is never paused, which the pause on a refused rescue makes false."
    fix: "After the sentence that ends \"neither is paused.\" add one line: \"A rescue of the code branch refused over a secret file is the exception, and pauses the run.\""
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/fabriccli/weft_verbs.go:231
    summary: "The help of lym fabric push does not say that it refuses a code push over a secret file in any unpushed commit, although the refusal sends the reader to this verb."
    fix: "In pushCmd's Long text, after the sentence about a side the remote rejects, add: \"A push of the code branch is refused when a commit origin lacks adds a secret file, also when a later commit deletes it: a file matching a pattern lym ships or one fabric.secret_paths adds. The error names each commit, file and pattern.\" Name the branch as the surrounding text does."
  - id: F10
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:36
    summary: "The change description does not name the changed test TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet as not run, which the list of changed tests left unrun requires."
    fix: "Under ## Tests add a sentence saying that TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet in cmd/lym, whose limits changed, was not run on its own, with its call: lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'. If the description's check refuses the line for a forbidden term, name the test and its package alone. In this round that call answered that the tier is carried from an earlier pass of the same tree, so it ran no test."
  - id: F11
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:30
    summary: "The board entry asks that agents' own plain git push be covered or reported to the parent as open; the change leaves it open and says so in the description, but the decision record holds nothing that shows the parent accepted it."
    fix: "Leave the code and the Left open section in place and defer this finding to the run's parent. The record it needs is a ruling that accepts the gap, or one that asks for it to be closed, since the edit directives of both engines still permit an agent to push its own worktree's commits."
---

The check itself is sound on the paths it covers.
The pair push, the detached push, parent and prime tips, the retry, the unnamed-tip reset, rescue branches and the owed tip of a hand-over all read the commits origin lacks before they send, and they send no commit past the one read.
Two archive-tag flows are not covered, and one of them runs when a refused run is cancelled, which is why the verdict is BLOCKING.

What I settled on the focus questions, beyond the findings:

- **Checked commit against sent commit.** An empty branch falls to `PushRebaseFree`, which fails on the same unreadable branch, so nothing goes out unchecked. A `HasUnpushed` error still runs the check, and a false answer means the upstream's tracking ref already holds HEAD.
- **The commits read.** Hiding `refs/remotes/origin/*` leaves out what origin's branches held when last fetched. A parent merge brings no refusal for commits origin already has.
- **`AddedPaths`.** I ran the same `git log` flags in a scratch repository. A file added only in a merge's resolution is listed under the merge, a file from a side branch under its own commit, and both framings git uses are parsed.
- **Weaver's removal.** I found no leftover name in code, specs or `pattern/`, and each `Loosened-Check:` trailer matches a removal in the diff.

I ran no test that drives the uncovered flows; those findings rest on reading the code.

### [BLOCKING] Cancelling a refused run publishes the secret file

**Location:** internal/fabriccore/taskbranchdiscard.go:107
**Issue:** `DiscardOriginRule` lists an `ActionTagPush` for `facts.LocalTip` in the code store. `runTagPush` hands it to `pushArchiveTag`, which checks nothing. `lym batten cancel <slug> --remove` reaches it through `removePairAndBranch`, and the board cleanup through `discardTaskBranchIfPresent`. A run paused over a refused push is a likely one to cancel, and the cancel then sends the same commits to origin under `archive/<slug>/<tip>`. `OwedTagPushes` pushes code tags left by an earlier teardown the same way. Neither flow is listed under the change description's open points.

### [BLOCKING] The push refusal does not name the config key in full

**Location:** internal/fabriccore/secretpush.go:31
**Issue:** `PATTERN-config-key-names` asks for `<module>.<dotted path>`, rendered through `configengine`'s helper. The new message reads "fabric.yaml's secret_paths". The package already renders its other keys with `configengine.KeyName`. The commit refusal has the same older wording, but this message is new. The severity follows the rule that every violation of a listed constraint is BLOCKING.

### [MEDIUM] A secret file stops a hand-over instead of being left out of it

**Location:** internal/fabricengine/ownerarchive.go:133
**Issue:** `readOwedTip` skips the owed tip, but `HandOverRule` then archives the pair's code side first, and that archive now fails on the same commit. A failed action ends the flow, so the records tip is not archived, no notice is posted and no mark is written. `HandOver` has already ended the run's processes by then, and each later attempt fails the same way. An untracked `.env` has the same effect, because the archive commits uncommitted files off the tip; the refusal then asks for a rewrite of a commit no branch holds.

### [MEDIUM] A refusal under a hub pause leaves the run unpaused

**Location:** internal/loomcli/prepush.go:312
**Issue:** The pusher pushes under a pause of the hub. `c.pause` returns false whenever any entry covers the run, so the refusal adds no entry of the run's own. The failed-push record then keeps the pusher from starting, so nothing refuses again. When the hub's pause lifts, the run goes on, while the board entry asks that the refusal stop it. The record's own notice is still mailed.

### [LOW] The hand-over's tag of the parent tip is not checked

**Location:** internal/fabriccore/handover.go:236
**Issue:** `runOwnerTag` makes and pushes the tag with no check. The pair's own archive runs first and is checked, so what gets through is mainly a file added in the parent's merge commit.

### [LOW] A retry can send an abandoned commit

**Location:** internal/fabricengine/pushclassified.go:363
**Issue:** `CheckedTip` is read once, and the retry sends it after a fetch and a backoff. The base sent the branch ref, resolved at each push. A branch amended in between now leaves a commit on origin that the branch lacks, and the next push is refused as diverged.

### [LOW] A failed pause repeats its notice

**Location:** internal/loomcli/prepush.go:354
**Issue:** A refused rescue is an owed attempt, so the pusher tries again. Each attempt calls `pauseOnSecretFile`, which posts whenever the pause fails, and the `quiet` flag skips the guard that other failed rescues pass.

### [LOW] PATTERN-owner-machine still says a rescued run is never paused

**Location:** pattern/PATTERN-owner-machine.md:28
**Issue:** The sentence ends "neither is paused". The diff updated `PATTERN-pair-remote.md` for the new pause and left this file.

### [LOW] The push verb's help omits the refusal

**Location:** internal/fabriccli/weft_verbs.go:231
**Issue:** The help of `commit` describes its secret-file refusal. The help of `push` lists the other reasons nothing is pushed, but not this one.

### [LOW] The change description leaves out a changed test that was not run

**Location:** _lym/landing/summary.md:36
**Issue:** The list of changed tests left unrun names `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet`, and the description's Tests section does not.

### [LOW] The open route through a plain git push awaits the parent

**Location:** _lym/landing/summary.md:30
**Issue:** The change description and `PATTERN-fabric-boundary.md` both say that an agent's own `git push` is not checked. The board entry asks for that gap to be reported to the parent, and the decision record shows no answer to it.

## Rejected

- Only the pusher pauses the run on a refusal (lens code-scope, finding 3): `pushTask` in `internal/landingshed/finalize_pr.go` turns a refused `PushTask` into a landing halt with the push's way forward, so the row stops for the parent. The lens did not trace the row, and showed no push that goes on past the refusal.
- An old Weaver state file with outcome `secret_file` gives the next attempt no failure digest (lens code-affected-set, F6): the repository keeps no compatibility code for removed values, and the attempt still runs and is judged as any other.
- The way forward for an uncommitted secret file as a finding of its own (lens code-correctness, finding 2): merged into F3, whose fix removes the refusal.
- The discard, owed-tag and parent-tag gaps raised together (lens code-affected-set, F2) and the discard gap alone (lens code-scope, finding 1): kept as F1 and F5, with F1 raised to BLOCKING because the cancel of a refused run reaches it.
- The `two-way` door in the change description (handler): a revert undoes the change, no config reinterpretation is applied, and an unknown failure class falls to the default way forward in an older binary.
