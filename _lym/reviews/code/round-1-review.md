---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/creelcli/doc.go:109
    summary: The creelcli package doc still says the daemon places only a tented sender and a program or EXTERNAL sender in no strand pane, leaving out the untented strand sender placementChecked now also places while the hub's tenting is on or cannot be read.
    fix: "In internal/creelcli/doc.go, replace the two lines reading \"The daemon places a tented sender by them,\" and \"and a program or EXTERNAL sender it finds in no strand pane while the hub's tenting is on or cannot be read.\" with three lines: \"The daemon places a tented sender by them.\" then \"It places an untented strand sender by them too,\" then \"and a program or EXTERNAL sender it finds in no strand pane, while the hub's tenting is on or cannot be read.\" so the doc agrees with placementChecked in internal/creelengine/server.go."
---

### [LOW] creelcli package doc omits the untented strand sender from placement

**Location:** `internal/creelcli/doc.go:109`
**Issue:** `placementChecked` (`internal/creelengine/server.go:319-333`) now checks an untented strand sender against the strand identity records while the hub's tenting is on or cannot be read, and `internal/creelengine/doc.go` says so.
The creelcli package doc, which describes the same wiring of the tenting seam, still names only a tented sender and a program or EXTERNAL sender in no strand pane, so the two package docs disagree.

## Holistic verdicts on the focus entries

- `senderTented`: a strand sender always has a pane, since `resolveSender` builds one only from a found pane (`internal/creelengine/identity.go:71-77`), so the unreadable-pane branch never reaches a strand; a nil seam reads untented, and an unreadable launch record reads tented with a Warn log.
  The removed Warn for an unreadable switch is not needed: the switch now decides only placement, and `placementChecked` treats its error as on, failing closed.
- `placementChecked`: an untented strand sender is checked while tenting is on or unreadable, which is the check it got before as a tented sender, so the rename-own-strand route stays closed.
  The orch is not wrongly refused: reed writes an identity record on every add (`internal/reedengine/strand.go:441`), and it was checked the same way before the change.
  The doc comment matches the code.
- Way-forward call sites: `noticeReturnedLocked` passes the sending hub's shortname and the message's sender, and `DeliverMachine` passes the remote sender's shortname and name; `refuseTentedInject` has one caller, updated.
  An inject of a command into an orch is pointed at a post, which can carry the ask for the command; no relaunch under tenter exists for an orch, so the post is the working route.
- Tests: the regression row `GuardsTheGoal_AnUntentedOrchOfATentingHubReachesAnUntentedStrand` fails under the old switch rule; the cross-hub table covers an orch and a non-orch receiver, and the machine test covers the sender being its own hub's orch.
- `PATTERN-agent-addressing`, `internal/creelengine/doc.go` and the `Tenting` comments agree with the code on when a sender is tented; the directive declares no PATTERN changes, and the Held-by tests all exist.
- The study preamble, its index entry, the commit messages and the change description describe the change as the diff makes it, and the `Root-Cause:` trailer names the defect the diff removes.
- Merge danger: the diff changes no record format, config meaning or outward push, so `two-way` and `creel` hold.

## Rejected

- lens:code-correctness LOW, a tented program sender in a tented orch's pane is pointed at that orch (`internal/creelengine/tenting.go:143-153`): the state needs an orch launch under tenter, which no orch start makes, and even then the post to the hub's orch is delivered and the orch's own onward send is refused with the relaunch-outside-tenter way forward, so the route still ends at the working fix.
