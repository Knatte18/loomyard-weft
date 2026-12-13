---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:77
    summary: "D4's guard bound is false: the destructive guard's allowlist exempts a whole file, so allowlisting housekeeping.go lifts every banned token there, not only the new delete token."
    fix: "In D4, replace the sentence that allowlists `internal/fabricengine/housekeeping.go` alone for the new token with: the guard in `cmd/lym/destructiveguard_test.go` gains a token-scoped exemption, a row naming one file and one banned token, and housekeeping.go is exempted from the new delete token only, every other banned token still scanned in it. Today `destructiveGuardAllowlist` holds whole-file `scankit.Entry` rows and the scan skips an allowed file entirely (destructiveguard_test.go:23, :217-219). Update D4's Rationale bound to say the same, and update the D4 guard criterion to pin both halves: the new token fails in any other fabricengine file, and any other banned token still fails in housekeeping.go. Update the PATTERN-fabric-boundary Review bullet (line 152-153) so its replacement sentence names the token-scoped exemption."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:85
    summary: "D5 adds reads of origin's tags and records branches but never says what a failed read does; read as an empty listing, every expired local copy is dropped as one origin no longer holds."
    fix: "Add to D5, after the keep list: an origin whose archive tags or records branches cannot be listed, or a store with no origin remote, drops no tag under the added rule; today's keep-all on an unread origin (housekeeping.go:203-207) is the precedent. Add a row for a failed origin read to the D5 tier-0 table that F9 asks for."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:62
    summary: "D3's and D5's branch rule maps a records branch to its slug with the reading machine's fabric.branch_prefix, a machine key, so a branch made under another machine's or an older prefix protects no tag and its covering tags are deleted while it stands."
    fix: "In D3's third bullet and D5's third keep condition, state that a records branch protects a slug whatever prefix it was made under: a tag `archive/<slug>/*` is kept while origin holds any records branch whose name is `<slug>` or ends in `/<slug>`. Evidence: `RecordsBranchName(t.cfg.BranchPrefix + slug)` at remoteleftover.go:76, `branch_prefix` as `configengine.CategoryMachine` in config.go `ConfigSpec`, and template.yaml line 1 saying the value can change while pairs are live. Add a row with a branch under another prefix to the D3 tier-0 table criterion (line 141)."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:61
    summary: "D3 keeps a tag whose date cannot be read, but the reader the Notes point at fails the whole listing on one failed fetch or log, and D2 does not say whether such a failure ends the day or is retried."
    fix: "In D3's second bullet state that dating is per tag: a failed by-SHA fetch keeps every tag whose commit it was to bring and a failed log read keeps that tag alone, and the attempt goes on with the rest. In D2's day rule state that an attempt whose fetch failed after the listing ends the day like any listed one, its undated tags kept and counted. In Notes for the plan writer, second bullet, say that `RecordsArchiveTags` returns an error for the whole listing on one failed fetch or log (snapshotrecords.go:258-272), so the verb reuses its listing and fetch but not its error handling. Add an undatable row to the D2 criterion's retry rows if the day rule changes."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:90
    summary: "D5's pending-teardown keep misses two windows: another slug's removal on this machine whose local tag exists before its record is written, and a failed record write followed by a child that dies before its tag push."
    fix: "Add a keep condition to D5: a slug whose teardown lock is held exclusive, probed shared as `pendingTeardowns` does (pendingteardown.go:128-136), and probed only when the lock file already exists, so no lock file is created for a long-gone slug. The removal compacts at `SeamPairHandOver` before `finishTeardownHold` writes the record (runners.go:666-689), and the removing process holds that slug's lock throughout. In D5's Rationale, state the remaining bound: a failed `writePendingTeardown`, which is only logged (remoteteardown.go:485-487), followed by a child that dies before its tag push, loses that tag when origin lacks the slug's records branch."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:98
    summary: "A local copy of a tag origin expired counts as work origin lacks in clone's existing-hub count, so a machine that has not compacted since the expiry gets an existing-hub refusal over discarded run records."
    fix: "Add to D5 the rule for `countCommitsOriginLacks` and `tagsOriginLacksByTree` in internal/fabricengine/clone.go: a local `archive/` tag of the records store past the origin retention, which origin lacks and which D5's keep conditions do not keep, counts as no work. Alternatively state that the refusal stands and name its way forward. Unverified by the handler: the `HubWork` and `ExistingHubRefusal` chain in internal/fabriccore (cloneflow.go:244, clonerules.go:62,94), which the existing-paths lens read."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:32
    summary: "A tag's age is its run's last record commit, so a pair idle past the retention loses its records the day after its teardown, but the template comment D1 prescribes, the key's name and the PATTERN change tell the operator only of a retention."
    fix: "In D1's template-comment sentence, add that a tag's age is the committer date of its run's last record commit, not when it was archived, so a run idle past the value loses its records at the first attempt after its pair's teardown deletes its origin branch. In the Review bullet for `pattern/PATTERN-pair-remote.md` (line 151), ask the same statement of the new Archive tags section."
  - id: F8
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:117
    summary: "D4's per-ref outcomes rest on git facts the Constraints do not state or pin: in one leased multi-ref delete push each ref gets its own result, a leased delete of a tag already gone is refused as stale, and the deleted ref's line carries no arrow."
    fix: "Add a Constraints bullet: Git fact, observed with git 2.53.0 by `git push --force-with-lease=refs/tags/archive/s/a:<A> --force-with-lease=refs/tags/archive/s/b:<A> --force-with-lease=refs/tags/archive/s/gone:<A> <origin> :refs/tags/archive/s/a :refs/tags/archive/s/b :refs/tags/archive/s/gone`, with b moved on origin and gone absent: exit 1, origin keeps b, and stderr reads ' - [deleted] archive/s/a', ' ! [rejected] (delete) -> archive/s/b (stale info)', ' ! [rejected] (delete) -> archive/s/gone (stale info)'. So the non-atomic push deletes the refs whose lease holds, refuses the moved and the absent ones, and the push round's `pushedRefLines` reads an arrowless deleted line as success. Name D4's gitrepo test as the pin."
  - id: F9
    severity: MEDIUM
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:147
    summary: "D5's selection rule has no stated home in fabriccore and no tier-0 criterion; its keep conditions guard the last copy of a run's records, yet only the pending-record keep is pinned, at tier 1."
    fix: "In D5 state that its selection lives in `internal/fabriccore/housekeeping.go` beside `DroppableArchiveTags`, under PATTERN-fabric-core. Add one tier-0 table criterion for it: a tag past the origin cut that origin lacks is dropped; one at the cut, one origin holds, the removed slug's, one with a pending-teardown record, one whose slug has an origin records branch, and any tag under an unread origin (F2) are kept. Keep the tier-1 D5 criterion as the one broad flow test."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:74
    summary: "D4 says the delete runs in the push round under the remote-refs lock, but a round runs under its own round lock, the existing remote deletes run outside the remote-refs lock, and a tag has no tracking ref."
    fix: "In D4's second sentence, replace 'under the remote-refs lock' with 'under the round lock', and add that the operation queues one round request per tag, each with its own lease, before the round runs. `pushInRound` queues one refspec per call (pushround.go:97-122)."
  - id: F11
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:75
    summary: "D4's Windows command-line bound counts on 'the few refs another caller's round may add', but a round sends every request queued for a URL in one git push with no cap."
    fix: "In D4, either cap the refs one git push of the round carries, splitting a larger queue across pushes, and state that cap as the bound, or state the command-line length a full batch plus a typical round leaves free. `runPushRound` batches every queued request per URL (pushround.go:175-224)."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:146
    summary: "The gitrepo criterion asks for a push of more refs than the batch count, but D4 gives the batch count to the verb, and the gitrepo operation has none."
    fix: "Rewrite the D4 gitrepo criterion: a tier-1 gitrepo test pins per-ref outcomes in one leased multi-tag delete, where a tag at its expected commit is deleted, a moved tag is refused and a tag already gone is refused, each answered on its own. Move the batch split to the D3, D4 fabricengine criterion (line 142-144), whose origin then holds more old tags than the batch count."
  - id: F13
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:50
    summary: "D2's rationale claims one deleter per hub, but the Owner seam returns an empty owner when none is recorded, so the gate then admits every machine's prime dobby."
    fix: "In D2's Rationale, state the bound with no recorded root owner: every machine's prime dobby may attempt, and the lease keeps two deleters from deleting a moved tag; their refusals count as refused. Unverified: how the hub wiring in `internal/beamcli/dobbyprime.go` judges an empty owner, which neither the handler nor the lens found."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:124
    summary: "The claim that a run whose tag is expired leaves lym report is false on a machine that still holds the local copy, since RecordsArchiveTags lists local tags first."
    fix: "In the Constraints bullet (line 124) and the `internal/reportengine/doc.go` Review bullet (line 154), say a run leaves the report once origin expired its tag and this machine's compaction has dropped its copy (snapshotrecords.go:224-228)."
  - id: F15
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:152
    summary: "The fabric-boundary Review bullet leaves three background sentences the change falsifies: origin's copy is never deleted, a deleted tag stays fetchable from origin, and boltsquash.go is the one exception to the chokepoint."
    fix: "Extend the `pattern/PATTERN-fabric-boundary.md` Review bullet: Store housekeeping's 'origin's copy is never deleted' and 'An archive tag it deletes stays fetchable from origin' are rewritten for the origin expiry and D5's rule, and Destruction chokepoint's 'The one exception is the allowlisted leased push of `boltsquash.go`' names housekeeping's exemption too."
---

### [BLOCKING] D4's guard exemption covers the whole file, not one token

**Location:** `_lym/discussion/decision-record.md:77`, D4 and its Rationale.

**Issue:** `destructiveGuardAllowlist` holds whole-file rows, and the scan returns before checking any token in an allowed file (`cmd/lym/destructiveguard_test.go:23`, `:217-219`).
Allowlisting `housekeeping.go` therefore exempts it from `RemoveAll(`, `os.Remove(`, `.DeleteRemoteBranch(`, `.UpdateRemoteBranchLeased(` and every other banned token.
D4 states that only the new operation is let through there.
This guard downgrade has a false bound, so the attack-surface rule raises it.
The PATTERN background would then document a narrower exemption than the code has.

### [MEDIUM] D5 is silent on an origin it cannot list

**Location:** `_lym/discussion/decision-record.md:85`, D5.

**Issue:** D3 says an origin that cannot be listed deletes nothing.
D5 adds two new origin reads and gives neither a failure rule.
Its drop condition, "origin no longer holds", reads true on an empty map.
A failed read could therefore delete every expired local copy that has no pending record.

### [MEDIUM] The branch rule depends on a machine-local branch prefix

**Location:** `_lym/discussion/decision-record.md:62`, D3 bullet three and D5's third keep.

**Issue:** A records branch is `RecordsBranchName(BranchPrefix + slug)`, and `branch_prefix` is a machine key that may change while pairs are live.
The root owner maps origin's branches to slugs with its own prefix.
So a leftover branch made under another prefix protects no tag, and `Add`'s replace coverage is lost while the branch stands.

### [MEDIUM] Per-tag dating and fetch failures are undefined

**Location:** `_lym/discussion/decision-record.md:61`, D3 bullet two, with D2's day rule and the Notes.

**Issue:** D3 keeps an undatable tag, but `RecordsArchiveTags`, which the Notes point at, errors on one failed fetch or log (`internal/fabricengine/snapshotrecords.go:258-272`).
Copied as is, one bad tag fails every attempt, the hourly retries fail too, and nothing ever expires.
D2 does not say whether a fetch failure after a good listing ends the day.

### [MEDIUM] The pending-teardown keep has two open windows

**Location:** `_lym/discussion/decision-record.md:90`, D5's second keep.

**Issue:** First window: another slug's removal on this machine makes its local tag at its local half, then compacts at `SeamPairHandOver` before `finishTeardownHold` writes its record (`internal/fabricengine/runners.go:666-689`).
A concurrent removal's compaction in that interval sees the tag with no record.
Second window: a failed `writePendingTeardown` is only logged (`internal/fabricengine/remoteteardown.go:485-487`).
In either window, if origin lacks the slug's records branch, D5 drops the only copy.

### [MEDIUM] Expired local copies block clone's existing-hub check

**Location:** `_lym/discussion/decision-record.md:98`, D5.

**Issue:** `countCommitsOriginLacks` counts commits reached from local tags that origin does not hold by name and tree (`internal/fabricengine/clone.go:665-714`).
After D3 deletes a tag on origin, every machine's copy counts as work until D5 drops it.
D5 drops it only at that machine's next removal.

### [MEDIUM] Operator-facing text omits how a tag's age is counted

**Location:** `_lym/discussion/decision-record.md:32`, D1's template comment.

**Issue:** D3 dates a tag by its run's last record commit and accepts that an idle pair's fresh tag expires at the next attempt.
The key's name reads as days a tag is retained.
Neither the template comment D1 prescribes nor the PATTERN change tells the operator that a run idle past the value loses its records right after its teardown.
This answers the focus's third question: the age rule is consistent with D3 but not with what the operator is told.

### [MEDIUM] D4's git behaviour is stated without its observed result or pin

**Location:** `_lym/discussion/decision-record.md:117`, Constraints.

**Issue:** The Constraints pin the lease on one ref.
D4's "gives each ref its own outcome" rests on facts left unstated: a multi-ref leased delete push is non-atomic, a delete of a tag already gone is refused as stale, and a deleted ref's line has no arrow.
The handler ran that push against a throwaway origin with git 2.53.0.
git deleted the held tag, refused the moved and the absent tag as `(stale info)`, and exited 1.
The push round's parser handles that output (`internal/gitrepo/pushround.go:264-276`), so the design holds once the fact is recorded.

### [MEDIUM] D5's rule has no tier-0 home or table

**Location:** `_lym/discussion/decision-record.md:147`, the D5 criterion.

**Issue:** D3 places its rule in `fabriccore` and asks for a tier-0 table, but D5 does neither.
D5's keep conditions are the only guard on the last copy of a run's records.
The only criterion is one tier-1 assertion on the pending-record keep, which leaves the removal-slug keep, the branch keep and the cut unpinned.

### [LOW] D4 names the wrong lock

**Location:** `_lym/discussion/decision-record.md:74`.

**Issue:** `pushInRound` runs under the round lock (`internal/gitrepo/pushround.go:115`).
The existing remote deletes run outside the remote-refs lock (`internal/gitrepo/push.go:382-383`), and a tag has no tracking ref to write.

### [LOW] The Windows command-line bound depends on an uncapped round

**Location:** `_lym/discussion/decision-record.md:75`.

**Issue:** `runPushRound` puts every request queued for a URL into one git push, with no limit on how many.

### [LOW] The gitrepo criterion names a batch count the operation lacks

**Location:** `_lym/discussion/decision-record.md:146`.

**Issue:** D4 gives batching to the verb, so the gitrepo test cannot hold "more refs than the batch count".

### [LOW] "One deleter per hub" fails with no recorded owner

**Location:** `_lym/discussion/decision-record.md:50`.

**Issue:** The `Owner` seam returns an empty owner when none is recorded (`internal/dobbyengine/loop.go:70-72`), and `squashBoard`'s gate stops only on `elsewhere`.

### [LOW] The report claim ignores local copies

**Location:** `_lym/discussion/decision-record.md:124`.

**Issue:** `RecordsArchiveTags` lists the local tags before origin's, so the run still reports wherever the copy remains.

### [LOW] The fabric-boundary background keeps falsified sentences

**Location:** `_lym/discussion/decision-record.md:152`.

**Issue:** `pattern/PATTERN-fabric-boundary.md` says origin's copy is never deleted and a deleted tag stays fetchable from origin, in Store housekeeping.
It also names `boltsquash.go` as the one exception, in Destruction chokepoint.
The change makes all three false, and the Review bullet names only the banned-token sentence.

## Rejected

- bound-breaker 9 (the auto-follow premise is too broad): rejected. The only tags that name a standing branch's tip are the ones D3 keeps, so neither the Constraint's conclusion about expired tags nor its savings claim changes.
- walkthrough F3 (an annotated tag's lease refuses every time): rejected. lym writes only lightweight archive tags, and the failure mode keeps the tag, which is the safe outcome.

Focus entries, each driven:
- Pending-teardown coverage and an unlisted origin: F2, F5.
- D3's bounds against teardown order and `Add`: F3. The one-repository namespace holds: `refs/lym/tags/` cannot reach the code store's `refs/lym/code-tags/`.
- The age rule: F7.
- The git facts and the lock: F8, F10, F11.
- D2's gating, retry and outcome rules: F4, F13. An attempt whose deletes all fail ends the day, as stated, and the binary check holds.
- Acceptance criteria: F1's guard criterion, F9, F12.
