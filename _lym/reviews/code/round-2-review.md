---
verdict: APPROVED
findings:
  - id: F1
    carries: F4
    severity: MEDIUM
    class: decision
    location: lymnet/farmlisten/deploy.go#deployRelease
    summary: While the caller keeps no release, deployRelease returns false and the release goes over the link through the farm's own lym; the finding is held by the parent and no added entry settles it.
    fix: "Nothing for the fixer to build. The parent chooses one of two: (a) accept the link push for a caller with no kept release, guarded by the farm-side probe and restore; or (b) have the listener keep the farm's running release from the farm's offer before the first deploy. The decision record's ruling arbiter-r1-73d2f5 already chose (a): \"keep the link push for a caller that keeps no release yet, guarded by the farm-side probe and restore and already described in docs/gate-farm.md\". Its premises hold in the code read: report in lymnet/farmlisten/update.go calls keepServed whenever the farm's Hello names the caller's held serial as running, and offerRelease in lymnet/farmserve/offer.go offers only a release above the caller's held serial. The finding stays open only because the review rules close a held finding by an added entry's title, which the record does not carry; the parent closes it by such an entry."
prior:
  - id: F1
    status: resolved
    answer: "serveStored calls releaseStore.checkStoredPlugin for a farm-user server before any pairing starts, and running() excludes a release whose stored plugin tar fails checkPluginTar against manifest.PluginTreeHash; offerRelease, sendRelease and hello all read running(). The release-50 stage of TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn holds a tar that differs from its manifest."
  - id: F2
    status: resolved
    answer: "Accepted as fixed differently. recoverInstall starts the server, swaps back only when no farm server then connects, and marks the peer down with the cause; unusable is set only on the old entry's refusal line, so a transient error no longer demotes the peer."
  - id: F3
    status: resolved
    answer: "runDeploy writes pending.json with installing true before installOn, and resumeDeploy checks such a record and swaps back without writing failed.json."
  - id: F4
    status: open
    answer: Held by the parent and no added entry settles it; carried as F1 with the ruling quoted.
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
    answer: Accepted as fixed differently; startAndCheck retries a failed start within the bound and gives the wait for the report the bound anew.
  - id: F8
    status: resolved
    answer: Accepted as fixed differently; swapBack writes the kept release as pending and installing before its install, and swapBackAndReport posts nothing once the listener ended.
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
    answer: Accepted as fixed differently; deployRelease starts no deploy unless an older release is kept, and runDeploy's early returns close the farm's connection.
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
---

### [MEDIUM] The first release to a farm still goes over the link, held by the parent

**Location:** lymnet/farmlisten/deploy.go#deployRelease

**Issue:** Carried from round 1's F4.
The arbiter's ruling arbiter-r1-73d2f5 chose to keep the link push for a caller that keeps no release yet, and its premises hold in the code.
The review rules still close a held finding only by an added entry's title, so it stays open for the parent and asks nothing of the fixer.

## Focus answers

- Plugin binding: a farm-user server checks the stored plugin tar against the manifest's tree hash at start, in `lymnet/farmserve/serve.go` `serveStored`, before any pairing starts.
  `releaseStore.running()` then reports no running release for it, so `Hello.ReleaseRunning`, `offerRelease` and `sendRelease` never name or serve it.
  `store` clears the mark for a link-pushed release, which `checkPlugin` checked.
  `restorePrevious` in `lymnet/farmserve/update.go` builds a fresh store without the check, but it only gives the release up, so that only errs toward refusing.
  The release-50 stage of `TestAFarmSwapsOnlyToAVerifiedNewerReleaseAndCarriesItOn` covers a tar that differs from its manifest.
  Not a defect.
- Failed install: `recoverInstall` starts the server on whatever lym the farm machine holds, and installs the kept release only when no farm server then connects.
  It then marks the peer down with a cause that names `lym gate farm replace-listener`.
  Only the old entry's `command "release-install" is none of` refusal sets `unusable`, so a transient error does not demote the peer.
  A transient error leaves the farm unused by this hub until its connection is next made.
  That farm runs another build than the caller's, so it takes none of the hub's runs either way.
  Not a defect.
- Interrupted install: `pending.json` is now written with `installing: true` before `installOn`.
  `Run` resumes any pending record under the deploy lock, and a failed check of an unconfirmed install swaps back without writing `failed.json`.
  It then closes the farm's connection so the next Hello deploys again.
  Not a defect.
- Docs and patterns: `pattern/PATTERN-gate-farm.md`, `lymnet/farmserve/doc.go`, `docs/gate-farm.md` and `pattern/PATTERN-lym-release.md` each say that the login serves `release-install` itself and hands every other word to `lym farm entry`.
  `LoginScript` does exactly that: it runs `exec <installDir>/lym farm entry "$peer"` unless `SSH_ORIGINAL_COMMAND` is `release-install`.
  Each also places the plugin check at the farm server's start, as the code does.
  Not a defect.

## Checks run

- `go build ./internal/gatecli ./internal/lymdirs`, `go vet ./internal/farmlive`, and `go vet` over `lymnet`'s `farmlisten`, `farmserve`, `peerengine`, `netdirs`, `testkit/farmkit` and `testkit/farmstart`: clean.
- `lymnet/internal/filelock` wraps a `flock(2)` lock, so the login's `flock` on the release install lock excludes the farm server's `lockReleases`.

## Rejected

- The deploy lock's one-second poll in `Deploy.lock` added to the ticker allow list of `cmd/lym/daemonwakeups_test.go`.
  The poll spawns nothing and wakes at the one-second floor.
  PATTERN-daemon-wakeups asks for backoff only from a wake that spawns a process or captures a pane, and the guard's way forward is to list the loop.
  This is no loosened check.
