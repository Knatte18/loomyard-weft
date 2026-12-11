---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/creelengine/server.go:331
    summary: A tented session that strips its own reed.json entry and signs with a program claim reaches the placement check only when tenter gives it another network namespace, so the stripped-entry case the change claims to catch can skip the check
    fix: "In `daemon.resolve` (internal/creelengine/server.go), run the placement check also for a sender that is not `KindStrand` and not judged tented, whenever `d.opts.Tenting` is set and `d.opts.Tenting.HubTenting()` reads on or fails: call `PlacedPanes()` (refusing on its error as the tented branch does) and refuse when the records bind a pane in the peer's ancestry while reed's state places the peer in none, which is the `stated == \"\"` branch of `checkTentedPlacement`. Add one row to `TestDaemon_TentedSenderMail` in internal/creelengine/tenting_test.go: pane \"\", `programClaim(\"ly:LOOM\")`, `&tentingFake{hubOn: true, placed: placedAs(alpha)}`, expecting the refusal text \"reed's state lists no strand in that pane\". Unverified: whether tenter always puts a tent in its own network namespace, which `senderTented`'s netns branch relies on; tenter's source is outside this repository. If it does, the operator may accept the gap instead, and the change description's stripped-entry bullet then names that it relies on the tent's network namespace."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelengine/doc.go:85
    summary: The placement refusal sits in resolve and so refuses every resolved verb (read, inbox, log, hook-read, hook-wait), not only posts, but the package doc and the change description say only that the sender or request is refused
    fix: "Keep the check in `resolve`: a peer whose pane the records give another strand must not read that strand's inbox either. In internal/creelengine/doc.go, after the line \"The sender is refused when reed's state gives its pane another strand than the records do, or no strand.\", state that the refusal covers every verb but deliver, confirm and the broker's, its own inbox reads included, so a tented strand with no record reads no mail until it has one. Add the same point to the `## Design decisions` section of _lym/landing/summary.md."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/identity.go:225
    summary: The no-record refusal's way forward says ending and starting the strand again writes its record, but reed writes the record only at the strand's add, never at a resume, replay or relaunch
    fix: "Reword the way forward of the `len(names) == 0` branch of `checkTentedPlacement` in internal/creelengine/identity.go to name removing the strand and adding it anew, since only the add writes its identity record (reedengine `StrandIdentity` doc). Keep the `APaneNoRecordBindsIsRefused` row's asserted fragment \"no strand identity record binds that pane\" unchanged. Unverified: the exact command a tented agent may run to remove a strand; the strand broker's refusal names `lym reed remove` from a host shell."
---

### [MEDIUM] The stripped-entry case reaches the check only through the tent's network namespace

**Location:** `internal/creelengine/server.go:331`

**Issue:** The check runs only when `sender.Tented` is true.
Take a tented session in a hub with `shuttle.tenting` on that deletes its own strand from reed.json and posts with a program claim such as `ly:LOOM`.
`resolveSender` finds no pane by reed's state, so it returns a program sender (`identity.go`, the `program != ""` branch after the pane checks).
`senderTented` judges a non-strand sender by its network namespace first (`tenting.go:83-89`); in the same namespace it falls to `paneOfPeer`, gets no pane and an empty `unreadable`, and answers untented (`tenting.go:101-104`).
`resolve` then skips `PlacedPanes` and `checkTentedPlacement`, and the post is signed as the lym program.
The summary lists this case ("reed's state lists no strand in a pane the records bind, so the session stripped its own entry to pass as EXTERNAL") as refused, and the `APaneReedsStateNoLongerListsIsRefused` row tests it only on `checkTentedPlacement` directly, never through `resolve`.
Whether the path is reachable depends on tenter giving every tent its own network namespace, which this repository does not show.

### [LOW] The refusal covers every resolved verb, and the docs do not say so

**Location:** `internal/creelengine/doc.go:85`

**Issue:** `serve` sends every verb but deliver, confirm and the broker's through `resolve` (`server.go:286-305`), so a tented peer that fails placement loses its reads too; the test comment at `tenting_test.go:285` says so.
Refusing reads is right for a spoofer, but a tented strand added before identity records were kept now gets no mail at all.
Neither the package doc nor the change description states it.
The goal names posts only, so this widening needs to be stated where readers look.

### [LOW] The no-record way forward names a step that writes no record

**Location:** `internal/creelengine/identity.go:225`

**Issue:** The message reads "way forward: end %s and start it again, which writes its record".
`reedengine.StrandIdentity`'s doc says reed writes the record at the strand's add alone, never at a resume, replay or relaunch.
An agent that relaunches or resumes the strand stays refused.

## Rejected

- Confining the placement check to the sending verbs (code-affected-set's first fix option): reads under a contradicted identity would then let a tented session read another strand's inbox, so the fix kept is to document the wider refusal (F2).
- Scope finding S1 (code-scope): the same defect as F2, merged into it; refusing reads to a peer whose identity the check contradicts is forced by the goal's own purpose and is not unrequested scope.
- The double-fork escape out of a pane's ancestry (code-correctness, noted outside its lens): it passes both the old and the new code, so the diff did not introduce it.
