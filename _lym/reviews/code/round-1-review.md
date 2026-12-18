---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/lymrelease/share.go:75
    summary: Share hashes the installed lym, then copies it by path unchecked, so a deploy's rename in between leaves the old manifest beside a new lym, which no later Share repairs
    fix: "In lymnet/lymrelease/share.go, have writeShare take the manifest's LymSHA256 (Share passes manifest.LymSHA256). After copyShared puts the lym in the share and before the manifest and signature are written, check the shared lym with fileHashesTo against that value. When it does not match, return an error naming the mismatch. The signature was removed first, so the share then holds no release and the next sync writes it again. Leave the plugin tar copy as it is."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/sharedrelease.go#takeShared
    summary: a shared release that passes sharedOffer but fails staging (plugin tree hash, lym SHA-256, copy) is copied, unpacked and warned about again at every read, at least once a minute, for as long as it stays in the share
    fix: "In lymnet/farmserve/sharedrelease.go, keep on the updater the manifest serial and LymSHA256 of the last shared release whose staging failed, under u.mu. Have takeShared skip a release with that serial and build, logging at Debug, until the share offers another. Set the field where stageSharedPlugin or stageSharedLym returns an error, and clear it once a shared release is stored or taken. Leave the failures of a store or swap retried as now."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-daemon-wakeups.md:200
    summary: the list of unbounded waits names only the own-user server's read of its machine's release in installedrelease.go, not the new farm-user server's read of the release share through the same followRelease loop
    fix: "In pattern/PATTERN-daemon-wakeups.md, under the entry for the own-user farm server's read of the release its machine installed, add one for the farm user's farm server's read of the release share in `lymnet/farmserve/sharedrelease.go`: it waits from five seconds, doubling to a minute, for as long as the server serves; a `lymnet/internal/watch` event on the share also wakes it, never within a second of that event; and it spawns one probe only for a shared release it takes as an update."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: docs/gate-farm.md:318
    summary: the doc says a deploy on the machine reaches the farm user's server within a minute, but a deploy writes a release only on a machine that holds a release key; elsewhere the installed lym matches no held release and Share shares nothing
    fix: "In docs/gate-farm.md, in the new section on how a farm user's server follows its machine's release, change the sentence opening \"A deploy on the machine, or a release its peer service installs,\" so that it names a production deploy on a machine that holds the release key, which signs a release. Add that a deploy on a machine without the key shares nothing, since its lym matches no release the machine holds."
---

Judged against the decision record's Goal, which has no `Added after Discussion` entries and no rulings.
The diff builds what the Goal asks for:
- a release share the farm user can read, made by the peer setup script at revision 2;
- one writer of the share, the operator's peer service, through `lymrelease.Share`;
- a follow loop in farm-user mode that takes the shared release by a caller's push's checks, then probes and swaps;
- the F3 gap statement in `docs/gate-farm.md` replaced.

Every `p.conn` call site an update with no caller reaches is guarded.
The own-user path keeps its `followInstalled` behaviour through the factored `followRelease`.
A `-test-root` start clears the share.
No commit carries a trailer, and none is needed.
The directive declares no PATTERN changes.

### [LOW] Share can pair an old manifest with a new lym

**Location:** `lymnet/lymrelease/share.go:75`
**Issue:** `Share` checks `fileHashesTo(machine.Lym, manifest.LymSHA256)` at line 62.
It then copies `machine.Lym` by path in `writeShare`, with no check of the copy.
A production deploy renames a new lym over that path without taking the install lock.
If that rename falls between the check and the copy, the share holds the previous release's manifest and signature beside the new lym.
After that, every later `Share` stops at the installed-lym check and leaves the share untouched until the machine holds a release of the new lym.
The farm rejects that lym by its SHA-256, so nothing wrong runs.
The share stays broken meanwhile, and F2's repeated work follows from it.

### [LOW] A shared release that fails staging is staged again every read

**Location:** `lymnet/farmserve/sharedrelease.go#takeShared`
**Issue:** `sharedOffer` admits the release again at each read.
`stageSharedPlugin` copies its plugin tar, up to `maxUpdateBytes`, and unpacks it to check the tree hash.
`stageSharedLym` copies the lym too.
On failure both log at Warn and return false.
`followRelease` backs off only to a minute, so a share that stays in such a state costs a large copy, an unpack and a Warn line a minute.
The writer side (`shareRelease`) warns once per episode; the reader does not.

### [LOW] The unbounded-wait list lacks the farm-user share read

**Location:** `pattern/PATTERN-daemon-wakeups.md:200`
**Issue:** The rule's What counts list names each unbounded wait.
The diff reuses the loop in `installedrelease.go` for a new, never-ending wait in a farm user's server, which can also spawn a probe.
The new wait keeps the rule, waking at most once a second and backing off, and its timing lives in a file the scan's declared list already names.
So this is a gap in the catalogue, not a breach of the rule, and it is filed LOW rather than the lens's MEDIUM.

### [LOW] The gate-farm doc overclaims what a deploy shares

**Location:** `docs/gate-farm.md:318`
**Issue:** `tools/deploy/doc.go` states that only a production deploy on a machine that holds a release key signs a release, and that a machine without a key writes none.
`Share` shares only a release whose `lym` is the installed one.
So on a farm-user machine without the key, a deploy shares nothing.
The new sentence reads as if any deploy on the machine reached the farm user's server within a minute.
The sentence before it, on hand deploys, does not cover a keyless production deploy.

## Rejected

- No finding about tools/deploy not writing the share itself: the Goal only says tools/deploy provides no readable directory today, and the peer service carries a keyed deploy's release into the share within a sync.
- No missing-test finding for the `serveStored` and peer-service wiring of the share: a break there stops the follow silently but lands no wrong code and corrupts no record, so test economy admits no finding.
