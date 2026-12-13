---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/housekeeping.go#dateOriginArchiveTags
    summary: The by-SHA fetch puts every commit the store lacks on one git fetch command line, which passes Windows' 32,767-character limit at about 780 commits, while origin holds 2142 archive tags; the fetch then fails every day and no origin-only tag is ever expired on that machine.
    fix: "In internal/fabricengine/housekeeping.go, add a named constant beside originArchiveTagDeleteBatch, such as originArchiveCommitFetchBatch = 256 (about 10.5K characters of SHAs), with a comment that it keeps one fetch's command line within Windows' limit. In dateOriginArchiveTags, fetch the sorted, compacted missing list in chunks of at most that many SHAs, one repo.FetchWithArgs(\"--no-tags\", originRemoteName, chunk...) per chunk. Log each failed chunk's warning and go on with the next chunk, so a failed chunk leaves only its own tags undated and kept; the later SHAExists check per tag already reads the outcome. Update the function's doc comment from \"in one fetch\" to \"in fetches of a bounded count of commits\". Unverified: no Windows run was made; the limit and the count come from internal/shuttleengine/claudeengine/command.go:25 and an ls-remote of the hub's records origin."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#Merge danger
    summary: The change description calls the door two-way, but the diff ships code that deletes run records on origin irreversibly and pushes those deletes outward. It also changes the push round that every lym push goes through, which a one-word blast radius of fabric does not cover.
    fix: "In _lym/landing/summary.md, under ## Merge danger, change the line to \"**Door:** one-way\" and the blast radius line to \"**Blast radius:** hub\". Leave both lines one value each, as the final-summary spec requires."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-fabric-boundary.md:157
    summary: The new bullet about the prime dobby's daily job was inserted inside the compaction bullet, so the compaction's lines about running a full git gc or a geometric repack now read as steps of the origin expiry.
    fix: "In pattern/PATTERN-fabric-boundary.md, Store housekeeping, move the bullet that opens \"- The prime dobby's daily job runs `ExpireOriginArchiveTags`,\" with its three continuation lines so it sits after the line \"and otherwise a geometric repack with a multi-pack index, which deletes no object and is safe under concurrent git work.\". That leaves the two lines starting \"It then runs a full `git gc`\" at the end of the compaction bullet they belong to."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-pair-remote.md:48
    summary: Two docs still say that one git push carries every ref queued for a remote, which the new per-push cap makes false. They are the pattern background at pattern/PATTERN-pair-remote.md:48 and internal/runpusher/doc.go:68.
    fix: "In pattern/PATTERN-pair-remote.md line 48, replace \"one git push per remote carries every branch queued for it, and each push gets its own ref's outcome.\" with \"one git push per remote carries the branches queued for it, up to a capped count of refs per push, and each push gets its own ref's outcome.\". In internal/runpusher/doc.go line 68, replace \"which sends every branch queued for one remote in one git push.\" with \"which sends the branches queued for one remote in one git push, or in several once they pass a capped count of refs.\"."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2301
    summary: The overview says a pair's archive tag keeps its run records reachable after the branch is gone, with no limit, and its lists of the prime dobby's daily jobs at lines 307 and 1039 leave out the new expiry of origin's archive tags.
    fix: "In docs/overview.md line 2301, after \"The run's committed records thus stay reachable after the branch is gone.\" add the sentence \"With `fabric.origin_archive_tag_retention_days` on, origin deletes a records store's archive tag once it is past that retention, and each machine's records store then drops its copy.\". In line 307, after \"squashes the board branch's history daily behind `fabric.bolt_squash`,\" add \"expires the records store's archive tags on origin daily behind `fabric.origin_archive_tag_retention_days`,\". After line 1039, add a line \"  The prime's dobby also expires the records store's archive tags on origin once a day past the default-off `fabric.origin_archive_tag_retention_days`, under the same owner and pause gates, and records each changed outcome as a hub event.\"."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gitrepo/tagdelete.go#DeleteRemoteTagsLeased
    summary: The function resolves the push destination once per tag, and each resolution spawns git remote get-url --push, so a first expiry of about 2000 tags starts about 2000 git processes before any push.
    fix: "In internal/gitrepo/tagdelete.go, call r.resolvePushDestination(remote, \"\", ns) once before the loop over tags. When it fails, answer every tag with valid Expect the wrapped error (\"gitrepo: delete tags on %s: %w\") and return. Otherwise use that dest.url for every request. The branch argument only feeds the tracking ref and the upstream setting, and neither is read here (pushdestination.go resolvePushDestination)."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/fabricengine/housekeeping.go#ExpireOriginArchiveTags
    summary: The leases name the peeled commit that remoteTagsUnder maps a tag to. For an annotated archive/ tag on origin, the ref holds the tag object, so git refuses the delete as stale info every day and counts it refused.
    fix: "In internal/fabricengine/housekeeping.go, ExpireOriginArchiveTags, lease each tag on the SHA origin's ref holds, not the peeled commit. Either list origin's archive tags with a housekeeping-local reading of repo.ListRemote under archiveTagNamespaceAt that keeps each name's unpeeled SHA beside its peeled commit, date by the commit, and set TagLease.Expect to the unpeeled SHA; or count a tag origin advertises peeled as kept and never lease it. Leave remoteTagsUnder unchanged, since its other callers want the peeled commit."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubevents/importance.go:37
    summary: The Important doc comment names the board squash attempt as the dobby attempt kind classified by its actor, but it does not name the new archive tag expiry attempt, which is classified the same way.
    fix: "In internal/hubevents/importance.go line 37, replace \"A board squash attempt is also such a kind.\" with \"A board squash attempt and an archive tag expiry attempt are also such kinds.\"."
  - id: F9
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/landing/summary.md#What changes
    summary: The Guard bullet says the guard checks the delete token before the allowlist's early return, but the diff removes that early return and checks allowlisted files against the always-scanned tokens inside destructiveGuardFailures.
    fix: "In _lym/landing/summary.md, Guard bullet, replace \"It checks that token in every file, the whole-file allowlisted ones included, before the allowlist's early return.\" with \"It checks that token in every file, the whole-file allowlisted ones included, which a whole-file allowlist row no longer skips.\"."
---

### [MEDIUM] The by-SHA fetch is not bounded to a command-line limit

**Location:** `internal/fabricengine/housekeeping.go#dateOriginArchiveTags`
**Issue:** `dateOriginArchiveTags` passes every commit the store lacks to one `repo.FetchWithArgs("--no-tags", "origin", missing...)` call.
An `ls-remote` of this hub's records origin lists 2142 archive tags.
A store that lacks more than about 780 of their commits builds a command line past Windows' 32,767-character limit; the limit is cited at `internal/shuttleengine/claudeengine/command.go:25`, and lym builds for Windows.
That spawn fails, so every origin-only tag keeps a zero date and is kept.
The attempt still counts as listed and ends the UTC day, so it fails the same way every day.
D2's root-owner gating lets every machine attempt when no root owner is recorded, so a Windows machine without those commits never expires origin's tags, and only a warning and a high "kept" count show it.
D4 caps the push command line for the same limit; the fetch the same verb runs has no cap.

### [MEDIUM] The change description calls the door two-way

**Location:** `_lym/landing/summary.md#Merge danger`
**Issue:** The rubric treats a two-way door as a finding when the diff deletes data or pushes anything outward.
The diff adds `ExpireOriginArchiveTags`, whose leased pushes delete run records on origin for good once the retention is set; the template calls it irreversible.
It also changes `runPushRound`, which every lym push goes through, so a defect there reaches pushes outside fabric.
The spec at `_bolt/_lym/specs/loom/loom-final-summary-spec.md` calls the door one-way for data the change deletes and for anything pushed outward.

### [LOW] The origin-expiry bullet splits the compaction bullet in PATTERN-fabric-boundary

**Location:** `pattern/PATTERN-fabric-boundary.md:157`
**Issue:** The two lines "It then runs a full `git gc` while no other pair is live, and otherwise a geometric repack…" continued the compaction bullet ("It first deletes each local `archive/` tag…").
The new bullet "The prime dobby's daily job runs `ExpireOriginArchiveTags`" now sits between them.
So the doc reads as if the daily origin expiry runs gc and repack.

### [LOW] Two push-round descriptions still say one push carries every queued ref

**Location:** `pattern/PATTERN-pair-remote.md:48`
**Issue:** `pattern/PATTERN-pair-remote.md:48` reads "one git push per remote carries every branch queued for it".
`internal/runpusher/doc.go:68` reads "which sends every branch queued for one remote in one git push".
The diff caps one push at `maxRefsPerPush` and splits a larger queue across several pushes, so both lines are now false.

### [LOW] The overview misses the origin expiry

**Location:** `docs/overview.md:2301`
**Issue:** `docs/overview.md:2301` reads "The run's committed records thus stay reachable after the branch is gone.", with no retention limit.
Lines 307 and 1039 list each daily job of the prime's dobby and leave out the new expiry.
The decision record's Scope names "The guard, PATTERN, config template and doc changes that follow".

### [LOW] One push-destination spawn per tag

**Location:** `internal/gitrepo/tagdelete.go#DeleteRemoteTagsLeased`
**Issue:** `resolvePushDestination` runs `git remote get-url --push` for a configured remote (`internal/gitrepo/pushdestination.go`), and the loop calls it for every tag.
The destination URL depends only on the remote, so every call returns the same URL.
On a first expiry the per-tag spawns cost about one git process per tag before the round starts.

### [LOW] An annotated archive tag on origin is refused every day

**Location:** `internal/fabricengine/housekeeping.go#ExpireOriginArchiveTags`
**Issue:** `remoteTagsUnder` prefers the peeled `^{}` line, so an annotated tag maps to its commit.
The lease `--force-with-lease=<ref>:<commit>` then expects a value origin's ref does not hold, which is the tag object, and git answers `stale info`.
lym writes lightweight tags, so this hits only a hand-made annotated tag; it then counts as refused at every attempt and never expires.

### [NIT] The importance doc leaves out the new attempt kind

**Location:** `internal/hubevents/importance.go:37`
**Issue:** The comment names only the board squash attempt among the dobby attempt kinds classified by their actor.
`KindArchiveTagExpiry` is classified the same way.

### [NIT] The change description describes a removed early return

**Location:** `_lym/landing/summary.md#What changes`
**Issue:** The diff deletes `if allow.Allowed(f.Rel) { return }` from `TestNoDestructiveBypass_FabricengineProductionSource`.
It passes the allowlisted flag into `destructiveGuardFailures` instead, so no early return remains for the token to be checked before.

## Rejected

- `pushBatch` counting a ref with no status line as success after a dropped connection (code-correctness finding 2): git push sends its whole command list before receive-pack reports any ref status, so a report that holds a `!` line for one ref has processed every ref. A push that never reported has no lines and fails every ref through the `len(lines) == 0` case. The case named does not arise.
- Scope: the code-scope lens found every change traced to the goal or forced by a traced change, and nothing to raise.
