---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: lymnet/peerengine/login.go#LoginScript
    summary: The login installs the payload's plugin tar into the release directory without checking it against the signed manifest's plugin_tree_hash, so the path stores release content the trusted key did not sign.
    fix: "Bind the plugin tar to the signed manifest before the release counts as installed. The login checks only the signature, the platform and lym_sha256, then moves the plugin member into the release directory as it arrived. The link push checks the tree hash (lymnet/farmserve/push.go:53, incomingRelease.checkPlugin, comparing lymrelease.TreeHash of the unpacked tar with manifest.PluginTreeHash). A tree hash over paths, git modes and contents is impractical in sh, so put the check on the farm's side, where the farm's lym first reads the release. Make the farm server refuse a stored release whose plugin tar does not unpack to manifest.PluginTreeHash, the same check checkPlugin makes, once at server start and not on every Hello. Then releaseStore.running() (lymnet/farmserve/release.go:114), which fills Hello.ReleaseRunning (release.go:151), reports no running release for it. The caller's deploy check then fails and swaps back. Reword LoginScript's doc comment, docs/gate-farm.md's deploy step 1 and the PATTERN-lym-release deploy clause so they say where the plugin is checked. Extend TestAProbedReleaseIsInstalled's login case, or the swap stage of TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn, with a release whose plugin tar differs from its manifest's tree hash. Unverified: the start-time hook point in lymnet/farmserve, which was not read."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/deploy.go#runDeploy
    summary: A failed install leaves the farm with no start, no check and no swap back, and any install error, transient ones included, demotes the peer to link pushes for the rest of the listener's life.
    fix: "In runDeploy's installOn error branch (deploy.go:305-319), stop treating every install error as an unusable login. The login may already have ended the server (serverLockLines at login.go:109) before its install-lock wait (login.go:113) or a mv step refused. So after any install error, call startAndCheck on the kept release's serial. If that fails, run swapBack and post the outcome through Deploy.Report, as checkDeploy does. Set link.unusable only when the login's stderr shows it does not serve the word, the case of a farm machine whose setup script has not run since the login came. Leave a transient error, such as an SSH failure, the lock timeout or the install bound, to the next Hello's deploy. Check: exactly what the old `lym farm entry` prints when it refuses an unknown word was not read; match that text, or have the login print a fixed marker line that installOn tests for."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/deploy.go#runDeploy
    summary: The pending record is written only after installOn returns, so a listener that ends or dies while the remote login still completes leaves an installed release that is never checked or swapped back.
    fix: "Write the pending record before installOn (deploy.go:320 moves above the install), with a field saying the install has not been confirmed, for example `installing: true` in deployRecord. On the confirmed install, rewrite it without that field. In resumeDeploy, treat a record still marked installing like this: run the check, and on failure swap back to the kept release without writing failed.json, since the release may never have reached the farm. Treat a record without the mark as now. checkDeploy stays as is for the confirmed case."
  - id: F4
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: lymnet/farmlisten/deploy.go#deployRelease
    summary: While the caller keeps no release, which covers every farm's first release after setup, deployRelease returns false and the release goes over the link through the farm's own lym, the path the goal removes; no record entry licenses that fallback.
    fix: "The parent chooses one of two: (a) accept the link push for a caller with no kept release as it stands, with the farm-side probe and restore guarding it; or (b) have the listener keep the release the farm runs from the farm's release offer, which the listener already takes (accept.go control, FrameReleaseOffer). Then a kept release exists before the first deploy, and deployRelease never falls back for lack of one."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-gate-farm.md:50
    summary: The Forced-command logins clause still names only `lym farm entry` and `lym peer link`, though the farm user's forced command is now the root-owned login, which serves release-install itself.
    fix: "Extend the clause at pattern/PATTERN-gate-farm.md:50 so it names the farm user's login, /usr/local/lib/lymfarm/login, as the farm-user forced command. Say that it serves release-install itself, installing only a release the trusted key signed and running no lym, and hands every other word to `lym farm entry`. Name the test that holds its refusal, TestAProbedReleaseIsInstalled in internal/farmlive."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/farmserve/doc.go:251
    summary: The package doc still says a farm-user peer's SSH login runs `lym farm entry <peer>` as its forced command.
    fix: "At lymnet/farmserve/doc.go:251, say that a peer's SSH login as the farm user runs the farm user's login as its forced command, which hands every command but the release install to `lym farm entry <peer>`, and that RunEntry serves it."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/deploy.go#startAndCheck
    summary: Any Start error, a transient SSH failure of the pairing handoff included, counts as a failed check, so a good release goes into failed.json for good and is swapped back.
    fix: "In startAndCheck, when Start returns an error, retry it within the check bound before failing: start the bound's timer ahead of the first Start, and call Start again on a short tick until it succeeds or the timer fires. Only a timer that fires counts as a failed check."
  - id: F8
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/deploy.go#checkDeploy
    summary: A listener that ends during the swap back's check reports the swap back as failed and tells the operator to run the peer setup script, and leaves no pending record for that check.
    fix: "In checkDeploy, after swapBack returns, test h.deployCtx.Err(). When the listener ended, write the pending record with the kept serial, so the next listener's resumeDeploy checks the swapped-back release. Post no failure line for the swap back."
  - id: F9
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/deploy.go#checkDeploy
    summary: A failed.json that cannot be written, or a corrupt one, only warns, so failedSerial returns 0 and the failed release is deployed again on the next Hello.
    fix: "In checkDeploy, when writing the failed record fails, set a field on deployLink that holds the failed serial in memory. Have report take the larger of it and failedSerial. Include the write error in the line passed to Deploy.Report, so the orch learns that the rule is held only for this listener's life."
  - id: F10
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/deploy.go#installOn
    summary: An error from WriteReleasePayload, such as a missing kept plugin tar, is lost behind the login's exit status and is reported as the login's refusal.
    fix: "In installOn, capture the payload writer's error in a variable the goroutine sets, and join it to the returned error after spawn.Run. When it is set, return it as a local fault that does not mark the login unusable (see F2)."
  - id: F11
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/deploy.go#runDeploy
    summary: The early returns of runDeploy (no held release, kept at or above the serial, failed at or above it) leave a connected farm marked down for a deploy that never runs, and report already withheld its Provision.
    fix: "In runDeploy, after an early return, close the held conn of d.Peer, as the unusable branch does at deploy.go:310-317. The farm's next Hello is then reported afresh and gets its Provision."
  - id: F12
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/update.go:209
    summary: The new lacking cause names this machine's serial as failed when another hub's higher release failed.
    fix: "In report's lacking switch at update.go:209-211, name the failed serial: \"release %d failed its check on the farm machine after a deploy, so no release up to it goes there, this machine's release %d among them\", with failed and manifest.Serial."
  - id: F13
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmlisten/deploy.go#Deploy.lock
    summary: runDeploy and resumeDeploy take the deploy lock with a blocking filelock.Acquire that ignores the listener's context, so the listener's shutdown waits out another hub's whole deploy.
    fix: "In Deploy.lock's waiting path, poll filelock.TryAcquire on a one-second tick until it holds the lock or h.deployCtx ends, and return without deploying when the context ends."
  - id: F14
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlive/update_integration_linux_test.go:452
    summary: The test deploy's Start waits on <-started without watching its context, so a failed assertion ahead of it hangs the listener's cleanup in deploying.Wait.
    fix: "In the test's Start closure, replace `<-started` with a select on started and ctx.Done(), returning ctx.Err() on the latter."
  - id: F15
    severity: NIT
    class: consistency
    origin: handler
    location: internal/farmlive/releaseprobe_integration_linux_test.go:173
    summary: The Unsigned and SignedByAnotherKey subtests do not call t.Parallel, though they share no mutable state.
    fix: "Add t.Parallel() as the first statement of the inner t.Run closure in TheFarmLoginInstallsNoReleaseTheTrustedKeyDidNotSign."
---

### [BLOCKING] The login installs an unverified plugin tar

**Location:** `lymnet/peerengine/login.go#LoginScript`

**Issue:** The goal says the path takes only a release the farm's trusted key signed.
The login verifies the signature over the manifest, the platform and the lym's SHA-256.
It then moves the payload's `plugin` member into the release directory unchecked, though the manifest binds the plugin by `plugin_tree_hash` (`lymnet/lymrelease/manifest.go:31`).
The link push checks that hash (`lymnet/farmserve/push.go:53`, line 78).
The farm offers its running release's plugin tar to callers (`lymnet/farmserve/offer.go:53`), so content no key signed then travels on from it.
The code-scope lens raised the same gap as a MEDIUM scope finding; it is kept here at BLOCKING, since it breaks a security property the goal states.

### [MEDIUM] A failed install strands the farm and demotes the peer

**Location:** `lymnet/farmlisten/deploy.go#runDeploy`

**Issue:** The login ends the running server before it waits for the release lock and before its `mv` steps.
A refusal after that point leaves no server running.
`runDeploy` then only marks the link unusable and closes the connection: it starts nothing, checks nothing and swaps nothing back.
Every install error, a transient one included, sends later releases over the link through the farm's own lym for the rest of the listener's life.
The code-scope lens raised the unusable half too; the two are merged here.

### [MEDIUM] No pending record covers the install itself

**Location:** `lymnet/farmlisten/deploy.go#runDeploy`

**Issue:** `pending.json` is written only after `installOn` returns.
A listener that ends while the remote login completes leaves an installed release that nobody checks.
If that release starts but never connects, nothing swaps it back.

### [MEDIUM] First release still goes through the farm's lym

**Location:** `lymnet/farmlisten/deploy.go#deployRelease`

**Issue:** With nothing kept, `deployRelease` returns false and `report` pushes over the link.
The change description names this as the writer's own choice, and the record carries no entry for it.
The parent decides between the two choices the fix names.

### [MEDIUM] PATTERN-gate-farm's forced-command clause is stale

**Location:** `pattern/PATTERN-gate-farm.md:50`

**Issue:** The clause names only `lym farm entry` and `lym peer link` as forced commands that serve their session's words.
The farm user's forced command is now the root-owned login, which serves `release-install` itself.

### [LOW] farmserve's package doc names the old forced command

**Location:** `lymnet/farmserve/doc.go:251`

**Issue:** It still says the farm user's login runs `lym farm entry <peer>` as its forced command.

### [LOW] A transient start failure bans a good release

**Location:** `lymnet/farmlisten/deploy.go#startAndCheck`

**Issue:** A `Start` error is a failed check at once, so a release that would have served is recorded as failed and swapped back.

### [LOW] An interrupted swap back is misreported

**Location:** `lymnet/farmlisten/deploy.go#checkDeploy`

**Issue:** When the listener ends during the swap back's check, the orch is told the swap back failed and the operator must run the setup script.
No pending record lets the next listener confirm the kept release.

### [LOW] The failed-release rule rests on one file write

**Location:** `lymnet/farmlisten/deploy.go#checkDeploy`

**Issue:** If the failed record cannot be written or read, only a warning is logged, and the failed release deploys again on the next Hello.

### [LOW] A payload write error is lost

**Location:** `lymnet/farmlisten/deploy.go#installOn`

**Issue:** The writer goroutine's error goes only into the pipe, and the login's non-zero exit hides it.

### [LOW] An early-returning deploy leaves the farm marked down

**Location:** `lymnet/farmlisten/deploy.go#runDeploy`

**Issue:** `deployRelease` marks the farm down and `report` withholds the Provision.
`runDeploy` may then return without deploying, and the farm stays down with a false cause until it reconnects.

### [LOW] The failed-release cause names the wrong serial

**Location:** `lymnet/farmlisten/update.go:209`

**Issue:** With failed 41 and held 40, the cause says release 40 failed.

### [LOW] Deploy lock wait ignores the listener's end

**Location:** `lymnet/farmlisten/deploy.go#Deploy.lock`

**Issue:** `filelock.Acquire` blocks without a context, so the listener's shutdown can wait for another hub's install and check, twice over.

### [LOW] Test Start can hang cleanup

**Location:** `internal/farmlive/update_integration_linux_test.go:452`

**Issue:** The test's `Start` blocks on `<-started` alone, so the listener's cleanup hangs once an earlier assertion fails.

### [NIT] Inner login subtests are not parallel

**Location:** `internal/farmlive/releaseprobe_integration_linux_test.go:173`

**Issue:** The two table subtests skip `t.Parallel()`, which the Go testing conventions require when no shared mutable state stops it.

## Rejected

- Merge danger: the `two-way` door holds on a reading. A reverted caller still reaches farms through the login, which hands every other word to `lym farm entry`. The leftover login file and deploy records harm nothing. No finding.
