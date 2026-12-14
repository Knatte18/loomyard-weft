---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/09-listener-release.md:41
    summary: "Card 9 says ReleaseDown ahead of Down in State.DownReason keeps a dev or refused farm from taking runs, but the lease refusal hub.newRelay reads only held.farm.Down (internal/farmlisten/relay.go:119-121); DownReason feeds only status, the throttle bar and the SSH-forward error, so a dev or refused machine still leases the farm, against D6."
    fix: "In card 9, add `internal/farmlisten#hub.newRelay` to the Edit list (checked with validate-plan --overlay, no new blocking finding), and add an Intent line: `newRelay` refuses a lease while `held.farm.ReleaseDown` is set, naming that cause, beside its existing refusal on `Down`. Reword line 41 so the run refusal rests on `newRelay` and `DownReason` only reports it. Widen the dev row and the failed-probe row of `TestAnOfferedReleaseIsInstalled` to assert that a lease request over the socket is refused with the release cause, not only that `DownReason` names it. Unverified: that the widened row fails once the `newRelay` check is removed."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/08-release-install.md:36
    summary: "Install re-checks only the signature after it takes the machine-wide lock; the serial floor, the refused record and Holds that Decide checks are not re-run, so two hubs' listeners that decided on serials N+1 and N before taking the lock install N+1 and then rename N's older lym and lymfarm over it, breaking D6's serial-at-least-the-installed-release rule."
    fix: "In card 8's `Install` bullet, replace `verifies again` with: re-runs `Decide` over the same machine and offer once the lock is held, and returns nil without touching a file unless the verdict is install, so a serial below the release directory's, a refused serial or a release already held is never installed by the second listener. Add a `TestInstall` row: with the release directory already holding a higher serial, `Install` of the lower one renames nothing (the installed files keep their inode)."
  - id: F3
    severity: BLOCKING
    class: decision
    origin: handler
    location: _lym/plan/11-static-lym-build.md:28
    summary: "Card 11 has the implementer run the D2 Review criterion's container check, but D2 records that Neve has no container tool, and none is installed here (no docker, podman, nerdctl, buildah or systemd-nspawn on PATH), so the card cannot be carried out as written and stalls the run at that step."
    fix: "The parent chooses one: (a) the check runs off this run, by the operator on a machine with a container tool or on a receiving machine's older userland, and card 11 drops its container paragraph, saying the change description carries the command, image and output the operator observed and recorded through the parent; or (b) the operator installs a container tool on Neve before the batch, and card 11 names the tool and the image it uses. Either way card 11 names no step the implementer cannot run on Neve."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/02-release-manifest.md:3
    summary: "Card 2 creates the first tests of the new package internal/lymrelease but no testmain_test.go whose TestMain runs tmuxkit.Main, which PATTERN-test-isolation requires of every test package, and no later card adds one."
    fix: "In card 2, add `internal/lymrelease/testmain_test.go` to the Create list, and add an Intent line naming it: `internal/lymrelease/testmain_test.go`, untagged, holds the package's TestMain, which runs its tests through `tmuxkit.Main`, shaped like `internal/farmcore/testmain_test.go`. Checked with validate-plan --overlay, together with F13's change to card 2, with no new blocking finding."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:guard-reach
    location: _lym/plan/09-listener-release.md:38
    summary: "Card 9 puts ReleaseDown on the per-connection Farm, which greet rebuilds from each Hello and Run rewrites at each start, so after a reconnect or a listener restart a refused or dev machine leases the farm again until the farm's next offer; within one connection nothing ever clears it, such as after trust replaces the pin."
    fix: "In card 9, state the field's lifecycle: `greet` seeds `ReleaseDown` when the listener's `Release` machine is not production-stamped and the machine is linked, or when `ReadRefused` holds a serial equal to or above the Hello's `ReleaseRunning`; an offer's verdict of no install, current or install clears it, and dev or refused sets it. Add a row to `TestAnOfferedReleaseIsInstalled`: after a failed probe, a new connection's Hello naming the refused serial leaves the farm down before any offer."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/09-listener-release.md:46
    summary: "Card 9 hands each FrameReleaseChunk to receiveChunk aside from the mux's reader; Mux.Serve delivers frames one by one in order (internal/farmwire/mux.go:46-61), and a hand-off per frame loses that order, so the offset guard abandons a well-formed stream."
    fix: "In card 9's `control` bullet, state that `receiveChunk` appends each chunk to its part's spool on the mux's reader, in arrival order, since a file append is short, while only `offer`'s `Decide`, its fetch request and `Install` run aside from the reader."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/10-replacing-start.md:46
    summary: "Card 10 adds KindReleaseRefused to importantKinds, which makes internal/hubevents/doc.go:24 (Knock-offs, landings and run starts are important.) false, while the card lists that file under Uses only."
    fix: "In card 10, move `internal/hubevents/doc.go` from Uses to Edit (checked with validate-plan --overlay, no new blocking finding), and add to the Intent that its sentence on important kinds names the release-refused kind."
  - id: F8
    severity: LOW
    class: design
    origin: lens:guard-reach
    location: _lym/plan/09-listener-release.md:59
    summary: "Card 9 claims the listener ends only once the install lock is released, but runproc.EndRole sends SIGKILL 5 s after SIGTERM (internal/runproc/end.go endGrace) and startFarmListener calls it on a config change whenever ActiveRuns is 0, which never counts an install, so an install with its probe can be killed part way."
    fix: "In card 9, reword the end of the `hub` bullet: the wait covers the listener's own drain, a cancelled context and SIGTERM within EndRole's grace; an end by SIGKILL can cut an install part way, which D6 tolerates, since a part-way install leaves a file whose hash differs and the next offer installs again."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/08-release-install.md:41
    summary: "Card 8 skips each step whose target already hashes to the manifest's value, but the manifest holds no hash of the release directory, so step 4's skip condition is undefined."
    fix: "In card 8's step list, state step 4's skip: the release directory's manifest and signature bytes already equal the offered `Signed`'s."
  - id: F10
    severity: LOW
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/02-release-manifest.md:56
    summary: "WriteRelease's manifest-last order keeps a reader from a manifest with no tar only on a first write; replacing a release, a death after the tar and signature renames leaves the new tar and signature beside the old manifest, so the directory holds a tar of another release than its manifest names."
    fix: "In card 2's `WriteRelease` line, state that it first removes the directory's manifest, then writes the tar, the signature and the manifest in that order, so a death part way leaves no manifest and `ReadRelease` reports no release; and that a release directory with no manifest counts as empty for the serial floor (card 12) and `Decide` (card 8)."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/09-listener-release.md:58
    summary: "Card 9 adds the wait for an install under way to the listener's end, which makes internal/farmlisten/doc.go:165 (A listener told to drain refuses new leases and ends once no run is active.) incomplete, while the card lists that file under Extends, which allows only additions."
    fix: "In card 9, move `internal/farmlisten/doc.go` from Extends to Edit (checked with validate-plan --overlay, no new blocking finding), and add to the Intent that line 165 names the wait for an install under way."
  - id: F12
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/06-quarry-probe.md:11
    summary: "pattern/PATTERN-cli-cobra.md:66 says quarrycli uses internal/planglyph; the probe adds calls into lymrelease, lymtemp, buildvcs and output, and no card updates the line, while card 5 makes the matching update for machinecli."
    fix: "In card 6, add `pattern/PATTERN-cli-cobra.md` to the Edit list (checked with validate-plan --overlay, no new blocking finding), and add to the Intent that its quarrycli line names `lymrelease` and `lymtemp` beside `planglyph`."
  - id: F13
    severity: LOW
    class: design
    origin: lens:affected-set
    location: _lym/plan/02-release-manifest.md:3
    summary: "No card updates docs/overview.md for three statements the plan changes: its internal/ package tree gains no internal/lymrelease line, its machine verbs (around line 1165) gain no lym machine release key or trust, and line 1332 still lists lym quarry toc|glyphs|resolve|expand as quarry's verbs."
    fix: "In card 2, add an Extends list holding `docs/overview.md`, an Intent line saying the package tree gains a line for `internal/lymrelease`, and an `**ImpactSummary:**` line, which an Extends target requires. In card 5, add an Extends list holding `docs/overview.md`, with an Intent line naming the release verbs in the machine verbs paragraph. In card 6, add `docs/overview.md` to the Edit list, with an Intent line that rewords line 1332 to name the internal probe beside the four queries. All three were checked together with validate-plan --overlay, with no new blocking finding."
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:affected-set
    location: _lym/plan/01-release-dir-names.md:14
    summary: "Card 1 puts the release private key in the credential directory, but CredentialDirName's comment (internal/lymdirs/dirs.go:26-28) and internal/lymdirs/doc.go:12 say that directory holds lym's token files, and card 1 says doc.go stays as it is."
    fix: "In card 1, move `internal/lymdirs/doc.go` and `internal/lymdirs#CredentialDirName` from Uses to Edit (checked with validate-plan --overlay, no new blocking finding), drop the sentence saying doc.go stays as it is, and add to the Intent that both comments name the release key beside the token files."
---

### [BLOCKING] The release down cause never reaches the lease refusal

**Location:** `_lym/plan/09-listener-release.md:41`

**Issue:** The farm takes or refuses a run in `hub.newRelay`, which checks only `held.farm.Down` (`internal/farmlisten/relay.go:119-121`).
`State.DownReason` is read only by `lym gate status` (`internal/gatecli/farm.go:475`), the throttle bar and the SSH-forward error.
With `ReleaseDown` set and `Down` empty, every gate call still leases the farm, while D6 says a refused machine's gate runs stay on its own machine.
The planned `TestDownReason` row passes either way.

### [BLOCKING] Install under the lock re-checks only the signature

**Location:** `_lym/plan/08-release-install.md:36`

**Issue:** The machine-wide lock exists because two hubs' listeners on one machine act on offers at the same time.
Both run `Decide` before taking the lock, and `Install` re-checks only the signature.
Take listeners holding offers N and N+1: the one holding N+1 installs first, and the one holding N then passes verification.
Every step's target then differs from N's hashes, so it renames N's older binaries over N+1's.

### [BLOCKING] The container check cannot run on Neve

**Location:** `_lym/plan/11-static-lym-build.md:28`

**Issue:** D2 says Neve has no container tool, and that the Review criterion takes the check.
A search of PATH on this machine finds no docker, podman, nerdctl, buildah or systemd-nspawn.
Card 11 still tells the implementer to run the check in a container and record the output.
The card can only halt at that step or be skipped silently.
Where the check runs is the parent's or the operator's decision.

### [BLOCKING] The new test package has no TestMain

**Location:** `_lym/plan/02-release-manifest.md:3`

**Issue:** `PATTERN-test-isolation` requires every test package to run through `tmuxkit.Main` (`pattern/PATTERN-test-isolation.md:22-26`).
Card 2 creates the first tests of `internal/lymrelease`, and no card creates its `testmain_test.go`.

### [MEDIUM] ReleaseDown's lifecycle leaves the farm up after a reconnect

**Location:** `_lym/plan/09-listener-release.md:38`

**Issue:** `greet` builds a fresh `Farm` from each Hello (`internal/farmlisten/accept.go`), and `Run` writes a fresh record at start.
So a refused or dev cause lasts only until the connection ends, and the farm takes runs again until its next offer.
On one connection nothing clears the cause, for example once `trust` replaces the pin and clears the refused serials.
The refused record is durable, but the card never reads it outside an offer.

### [MEDIUM] Chunk hand-off loses frame order

**Location:** `_lym/plan/09-listener-release.md:46`

**Issue:** `Mux.Serve` calls `control` for each frame in turn on one reader (`internal/farmwire/mux.go:46-61`).
If each chunk goes to its own goroutine, chunks reach `receiveChunk` out of order.
Its offset check then abandons a well-formed stream.

### [MEDIUM] hubevents doc names the important kinds the card changes

**Location:** `_lym/plan/10-replacing-start.md:46`

**Issue:** `internal/hubevents/doc.go:24` lists knock-offs, landings and run starts as the important kinds.
Card 10 adds a fourth and lists the file only under Uses.

### [LOW] An EndRole can cut an install part way

**Location:** `_lym/plan/09-listener-release.md:59`

**Issue:** `startFarmListener` ends a listener of another config with no active run through `runproc.EndRole`.
EndRole sends SIGKILL after a 5 s grace, and a probe may take two minutes.
D6 tolerates the part-way install, but card 9's claim that the listener ends only once the lock is released does not hold.

### [LOW] Step 4's skip has no hash to compare

**Location:** `_lym/plan/08-release-install.md:41`

**Issue:** The manifest names hashes of `lym`, `lymfarm` and the plugin tree, but none of the release directory.

### [LOW] Replacing a release can leave a mismatched tar

**Location:** `_lym/plan/02-release-manifest.md:56`

**Issue:** Writing the manifest last guards only a first write.
If the writer dies while it replaces an earlier release, the new tar sits beside the old manifest.

### [LOW] farmlisten doc's drain sentence needs an edit, not an extension

**Location:** `_lym/plan/09-listener-release.md:58`

**Issue:** `internal/farmlisten/doc.go:165` states the listener's end condition, which card 9 changes, and the card lists the file under Extends only.

### [LOW] PATTERN-cli-cobra's quarrycli line goes stale

**Location:** `_lym/plan/06-quarry-probe.md:11`

**Issue:** `pattern/PATTERN-cli-cobra.md:66` names what quarrycli calls, and the probe adds callees.

### [LOW] The overview misses three changes

**Location:** `_lym/plan/02-release-manifest.md:3`

**Issue:** `docs/overview.md` lists every `internal/` package, the machine verbs and the quarry verbs.
The plan adds a package, two machine verbs and a quarry verb, and only cards 10 and 12 touch the overview, for the farm and deploy text.
One method gap covers all three.

### [LOW] The credential directory comments name only token files

**Location:** `_lym/plan/01-release-dir-names.md:14`

**Issue:** The release key joins that directory, and both comments that say what it holds stay as they are.

## Rejected

- affected-set finding 3, the `trust` Use token: card 5 names no Use string, since its `trust <machine> <public key>` repeats D3's wording, and `TestCLIForm_EveryCommand` reports a bad token at the implementer's own gate.
- affected-set finding 2, the `internal/quarrycli/verbs_test.go` header: that header describes the four verbs that file tests, which stays true once a probe is added; the overview part of the finding is kept in F13.
- Handler check of D1's tree hash against DiskTree: every tracked file under `plugins/ly` has mode 100644, and card 2's mapping matches D1's for every mode, so no file kind diverges.
- Handler check of card 8's commit comparison: production `lym` is built in a clean checkout, so `buildvcs.Running().Revision` is the full `vcs.revision`, which equals `git rev-parse HEAD` in card 12's manifest; `-trimpath` leaves VCS stamping alone.
- Handler check of card 10's claims: `startFarmListener` returns without starting while a live listener matches address, token and forward (`internal/gatecli/pair.go`), so the ordinary start and the end-and-start paths behave as card 10 states, and leave covers every listener with an active run.
- Handler check of card 12's read timing: `drop` writes an empty `Farms` when a listener's connection ends (`internal/farmlisten/accept.go`), so the hub read before the install, as card 12 orders it, is the read that still sees the connected farm.

## Focus departures

- "Cards 7 and 9, wire and transfer claims: confirm in farmwire, farmserve and farmlisten the free frame type numbers, the protocol version, that both control dispatches drop an unknown frame, how greetAs and its callers look, and whether the chunk size, fetch bound and mux reading let a full lym binary arrive without stalling gate traffic."
  Frame numbers 18 to 20 are free, `ProtocolVersion` is 13, both control switches have no default case, and `greetAs` has three callers in `update_test.go`.
  Whether a full `lym` stalls gate traffic depends on how the farm sends chunks, which is farm-release-swap's side.
  This round read only the listener's reader and did not measure a `lym` binary's size against the fetch bound.
