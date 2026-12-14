---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    carries: F1
    location: _lym/discussion/decision-record.md#D1
    summary: The plugin tree hash lists each file's mode without saying which mode, and the mirror writes permission bits masked by the local umask (tools/deploy/main.go:355), so a receiver whose umask differs from the signer's never matches, never holds a verified release, and reinstalls, renames and restarts at every offer, which is the endless loop F1 was raised for
    fix: "In D1 of decision-record.md, define the mode in the canonical listing as git's file mode, one of 100644, 100755 or 120000, never the on-disk permission bits: the signer takes it from the tracked files' git mode, and the receiver maps each file in the cache version directory to it (a symlink to 120000, a regular file with the owner's execute bit to 100755, any other regular file to 100644), so no umask enters the hash. In the lymrelease tier 0 criterion, extend the existing row \"a tree with a skipped plugin, and a tree mirrored once, both count as installed\" so the mirrored tree is also checked as installed when written under a umask other than the signer's."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D3
    summary: "D3 puts the pin, a receiving machine's whole trust root, in the per-user config directory beside machine.json, which no tent guard covers (internal/shuttleengine/tenterreach.go:82-87 guards the per-user state directory, lym's own directory and Bolt's config and scratch, never the user config directory), so a tent with a write grant there can replace the pin, against PATTERN-lym-files' Machine-wide state rule"
    fix: "In D3 of decision-record.md, place the pin file, and in D6 the refused-serial record, in a directory under the per-user lym state directory (standalonestate.UserStateDir) named by a lymdirs constant, beside the release directory D1 already puts there. tentGuards adds that state directory to the paths a confined session's start refuses a write grant to (internal/shuttleengine/tenterreach.go:82), so no further guard is needed. Reword D3's Bound so it names that guard instead of assuming one. Update the PATTERN-lym-files constraint line, which already lists the pin file and the refused-serial record, only if its wording names the directory."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md#D6
    summary: "D6 step 2 reuses tools/deploy's mirror, which removes the cache version directory and then recreates it (tools/deploy/main.go:316-320); an install that dies between those calls leaves the directory absent, which D1 and D6 then count as a plugin not installed and so as matching, so the machine settles on a verified release with the ly plugin gone and no later offer restores it"
    fix: "In D1 and D6 of decision-record.md, decide whether the plugin is installed from Claude Code's installed-plugins record (~/.claude/plugins/installed_plugins.json, which names ly@loomyard on Neve and which the mirror never touches), not from whether the cache version directory exists. An installed plugin whose cache version directory is missing or differs then fails the tree hash, so the next offer mirrors it again. Add to the lymrelease tier 0 criterion that a plugin the record names whose cache version directory is missing counts as not matching. Unverified: the record's shape on a receiver other than Neve; the fixer should name the record by its path through a lymdirs or lymrelease constant, not by a literal in the record."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    carries: F4
    location: _lym/discussion/decision-record.md#D4
    summary: "D4's failure paths for a release's lymfarm do not reach its own promises. restorePrevious returns before recording any refusal when no previous binary exists (internal/farmserve/update.go:484-486), so a release that fails its swapped start is never refused. The start script's probe of an installed release that fails runs no lymfarm, so nothing drops the release, and the script, which D5 lets fetch nothing while the farm holds one, stops with no way forward (internal/gatecli/pair.go:756-767). A fallback to previous leaves the newer release stored. updater.connected deletes lymfarm.previous at a swapped start's first connection (update.go:365-378), so the earlier release D4 keeps survives only until then."
    fix: "In D4 of decision-record.md, state: (1) a swapped start whose probes fail with no previous binary records the release's build and serial as refused and drops the stored release before it exits; (2) a start script whose probe of the installed release fails for a cause other than the machine treats the farm as holding no release, so it fetches the starting hub's build as for a farm without one, skipping a refused build; (3) a start script that falls back to lymfarm.previous makes the earlier release the stored one, or, when it cannot write that record, runs nothing and stops with the way forward; (4) whether updater.connected keeps lymfarm.previous when it is an earlier release's lymfarm. Either keep it, or drop D4's sentence that restorePrevious and the fallback bring back the earlier release after the first connection. In D5, make the sentence on a farm that holds a release defer to (2)."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F5
    location: _lym/discussion/decision-record.md#D4
    summary: "--repin's bound omits two things. runFarmStart refuses in a tent only when no listener is live (internal/gatecli/farmssh.go:571-578), so a tented session can repin. Every repin clears the farm's refused records, even a repin to the key the farm already pins, so every listener holding a refused release pushes it again and the farm repeats the hold, swap and failed probe."
    fix: "In D4 of decision-record.md, state that lym gate farm start --repin refuses in a tent through hubgeom.RefuseHubDaemonInTent whether or not a listener is live, and that a repin frame naming the key the farm already pins changes nothing, keeping the stored release and the refused records. Keep the bound sentence that any paired hub on a linked machine can repin, as it can already replace the server through its start script."
  - id: F6
    severity: MEDIUM
    class: design
    origin: handler
    carries: F11
    location: _lym/discussion/decision-record.md#D2
    summary: "D2 still rests on an unobserved fact: that the static lym's cgo tree-sitter parse runs on an older userland such as OSL46's. The record hands it to a Review criterion, and D6's install probe prints the commit and exits, which never reaches tree-sitter, so a static lym that fails there would pass the probe and be installed on every linked machine."
    fix: "Two choices, since Neve has no container tool to run the check (which docker podman finds neither). (a) Record the run before Plan: the operator runs, on OSL46 or on a machine with a container tool, the statically linked lym's `lym quarry toc` on a Go file of a checkout inside an older distribution's userland, and D2 states the command, the image or machine and the output observed. (b) Bound the gap in the design: in D6 step 1 of decision-record.md, the probe of a new lym also parses a small Go source it carries through quarry's tree-sitter grammars and fails unless it yields the expected table of contents, so a lym that cannot parse on the receiver's userland fails the probe, is recorded as refused, and leaves the old lym in place; keep the Review criterion, and add to the Open risks line that the parse on another userland is guarded by the probe and not yet observed."
  - id: F7
    severity: LOW
    class: design
    origin: lens:bound-breaker
    carries: F12
    location: _lym/discussion/decision-record.md#D6
    summary: "On the key-holding machine an unsigned production deploy, as D1 orders when the release directory is empty and no farm is connected, leaves Neve holding no verified release. The way forward D1 names, lym gate farm pair, starts a listener that D6 lets install the farm's older release over the fresh deploy, so the deploy machine rolls back."
    fix: "In D6 of decision-record.md, add to the install condition that a machine holding a release key never installs an offered release, since it is the signer. In D1, keep the lost-directory path on the Hello serials alone, which it already reads, and drop any reliance on the deploy machine installing the farm's release to restore its last serial."
prior:
  - id: F1
    status: open
    answer: The canonical listing settles a tree only when mode is git's mode; as written the on-disk mode follows the umask, so the endless reinstall remains on a receiver with another umask. Carried as F1.
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: open
    answer: The fixed-differently rule (drop the failed release, bootstrap, refuse) is sound, but the paths that must carry it out do not reach it, as restorePrevious and the start script show. Carried as F4.
  - id: F5
    status: open
    answer: Carrier, connection and effects are now stated; the bound misses the tent reach of --repin and the re-push a same-key repin causes. Carried as F5.
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: open
    answer: The rebuttal holds that the fixer could not run the check, but the rubric's deferred-research rule still applies to the record, and the install probe as designed would not catch the failure. The carried fix offers the record or a probe that guards it. Carried as F6.
  - id: F12
    status: open
    answer: The fixed-differently rule is accepted; its way forward rolls the key-holding machine back through D6. Carried as F7.
  - id: F13
    status: resolved
  - id: F14
    status: resolved
---

### [BLOCKING] Plugin tree hash depends on the umask

**Location:** `_lym/discussion/decision-record.md#D1`
**Issue:** D1's listing holds "its mode", and D6 mirrors through `copyEntry`, which opens each file with `info.Mode().Perm()` (`tools/deploy/main.go:355`), masked by the writer's umask. The walkthrough fork found Neve's cache files at 0664 and git's index at 100644. A receiver under umask 022 writes 0644. Read as on-disk bits, the listing never matches there, so D6's install condition fires at every offer: it removes and copies the plugin cache again, renames `lym` and restarts every long-lived `lym`. That is the endless loop the round-1 F1 fix meant to close.

### [BLOCKING] The pin sits outside every tent guard

**Location:** `_lym/discussion/decision-record.md#D3`
**Issue:** `tentGuards` (`internal/shuttleengine/tenterreach.go:82-87`) guards `userStateDir`, lym's own directory, Bolt's config and scratch and git paths, and no user config directory. The pin is the whole trust root of a receiving machine, so a tent granted a write there can install arbitrary code outside the tent at the next release. `PATTERN-lym-files` ("Machine-wide state") puts state a confined session must not reach under the per-user state directory, so this is a PATTERN violation, BLOCKING by the constraints.

### [BLOCKING] An interrupted plugin mirror loses the plugin for good

**Location:** `_lym/discussion/decision-record.md#D6`
**Issue:** `mirrorFiles` runs `os.RemoveAll(target)`, then `os.MkdirAll` (`tools/deploy/main.go:316-320`). A listener killed between the two leaves no cache version directory. D1 and D6 read that as a plugin not installed, which "counts as matching". After the binary steps the machine holds a verified release without `ly`, and no offer brings it back. The focus asked whether every interrupted install gets finished: this one does not.

### [MEDIUM] Failure paths of a release's lymfarm do not reach D4's rules

**Location:** `_lym/discussion/decision-record.md#D4`
**Issue:** `restorePrevious` returns before `refuse` when no previous binary exists (`internal/farmserve/update.go:484-486`). In the start script, a release server whose probe fails gets no `lymfarm` run to drop the release, and D5 lets the script fetch nothing while a release is held (`internal/gatecli/pair.go:756-767`). A fallback to `lymfarm.previous` leaves the newer release stored, and its holders push it again. `updater.connected` deletes the previous binary at the first connection (`update.go:365-378`), which D4 does not mention.

### [MEDIUM] --repin's bound misses its tent reach and the re-push

**Location:** `_lym/discussion/decision-record.md#D4`
**Issue:** `runFarmStart` (`internal/gatecli/farmssh.go:571-578`) refuses a tented caller only while no listener is live, so a tented session reaches the new flag. A repin also clears the refused records whatever key it names, so a refused release goes round the push, swap and failed-probe cycle again.

### [MEDIUM] Static lym's parse on an older userland stays unobserved and unguarded

**Location:** `_lym/discussion/decision-record.md#D2`
**Issue:** D2 says the parse "is not yet observed, and a Review criterion takes the check", which the rubric's deferred-research rule names as a finding. D6's probe only prints the commit, so the install would not catch a static `lym` that fails on OSL46. Neve has neither docker nor podman (checked with `which`), so the writer cannot gather the fact there: the fix offers the record or a probe that guards it.

### [LOW] The key-holding machine installs the farm's older release over its own deploy

**Location:** `_lym/discussion/decision-record.md#D6`
**Issue:** D1's empty-directory path deploys unsigned and names `lym gate farm pair` as the way forward. That listener holds a key and no pin, so D3 has it trust its own key, and nothing in D6's install condition stops it installing the farm's older release over the fresh deploy.

## Not raised

These are valid points below the incremental round's BLOCKING bar for a new finding, and no open prior finding carries them:

- interactions F-i1: D7's replacing start can replace a dev-stamped listener with a production one, against D5's dev-build sentence.
- interactions F-i2, bound-breaker 6: Scope's "runs as today" and the migration constraint's "alternates as it does today" overstate what an unlinked or pre-release machine keeps. Also, `buildCommand` passes no `-trimpath` (`tools/deploy/main.go:148`), so two hand deploys of one commit differ.
- interactions F-i4: D4 compares "key or pin" where D3 makes the trusted key decide.
- existing-paths 3: the update record keeps at most `maxRefusedBuilds` entries, so an evicted refused serial is pushed again.
- bound-breaker 5: with the release directory lost and the farm holding no release, a receiver's higher serial can outrank the new deploy.
- bound-breaker 7: D7's "next gate call" means the next untented one.

## Rejected

- walkthrough W2, a plugin version bump never mirrored: the `ly` plugin's version has stayed 1.0.0 through its whole marketplace history, and `syncPlugins` mirrors regardless of version, so the case is hypothetical (YAGNI).
- walkthrough W3, bound-breaker 2, bound-breaker 3, interactions F-i3, F-i5 and existing-paths 1 and 2 are merged into the findings above, so they are not listed separately.
