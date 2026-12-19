---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/creelcli/slackbridge_test.go#TestSlackBridge
    summary: "The unreadable-record row and the rig's readySlackBridge hand-write the error of another module (netstate.PeerDirs) in the peerDirs seam instead of provoking it in the real module, which PATTERN-test-stand-ins forbids; the row therefore never drives a meeting record that does not read through peerservice.ReadMeetings, the state D1's acceptance criterion names."
    fix: "In internal/creelcli/slackbridge_test.go, TestSlackBridge: make the peerDirs seam always return peerDirs (drop the `if tt.unreadable { return peerengine.Dirs{}, errors.New(\"no peer link\") }` branch). For a row with tt.unreadable, before the bridge is built, create a directory at the meeting record's path with os.MkdirAll(filepath.Join(peerDirs.State, netdirs.PeersDirName, netdirs.PeerServiceStateName), 0o755), importing github.com/Knatte18/lymnet/netdirs (exported constants, already imported by internal/peercli tests) and os if the file lacks it. records.ReadJSON's os.ReadFile then fails on the directory and ReadMeetings returns \"peerservice: read the meetings: read record: ...\". Change that row's wantErr entry \"the peer link's meeting record does not read: no peer link\" to \"the peer link's meeting record does not read: peerservice: read the meetings\". In internal/creelcli/cli_test.go readySlackBridge (line 354), replace the peerDirs error with `peerDirs: func() (peerengine.Dirs, error) { return peerengine.UserDirs(t.TempDir()), nil }`, an empty peer link with no record, which ReadMeetings reads as no meetings; drop the errors import only if nothing else in cli_test.go uses it. Unverified: that filelock.AcquireShared on the sibling .lock path succeeds or returns fs.ErrNotExist while the record path is a directory (lymnet/internal/filelock not read), and that the moved assertion still fails once the read-error branch of peerLinkStep is broken."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/role-slack.md:24
    summary: "The orch role's only line on posting across machines still reads that an orch posts to another machine while its slack button is on, so it still ties machine mail to the slack button after D1."
    fix: "Reword contracts/orchrole/role-slack.md line 24 as D5 words the post help, for example: \"As the hub's orch or a beam's orch, post to an orch on another machine with `lym creel post <machine>::<name> \"<text>\"`: over a peer link that carries mail to that machine without Slack, and otherwise while your slack button is on.\" Keep the two following lines on weighing machine mail unchanged."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: pattern/PATTERN-agent-addressing.md:28
    summary: "The Across machines rule now states the link-route send gate, but its Held by line names only the tests in internal/creelengine and internal/slackengine, not the internal/creelcli tests that hold the new clause."
    fix: "In pattern/PATTERN-agent-addressing.md, change the Held by line under ## Across machines from \"Held by the tests in `internal/creelengine` and `internal/slackengine`,\" to \"Held by the tests in `internal/creelengine`, `internal/creelcli` and `internal/slackengine`,\", leaving the rest of the sentence unchanged."
  - id: F4
    severity: NIT
    class: consistency
    origin: handler
    location: internal/creelcli/cli.go:472
    summary: "The help shortening dropped the only statement that --wait-reply also marks the message as expecting a reply (the removed line read that --expect-reply marks it, as --wait-reply does); neither the Long text nor the --wait-reply flag usage says so now."
    fix: "In internal/creelcli/cli.go postCmd, change the --wait-reply flag usage from \"wait for the reply to the message\" to \"wait for the reply to the message, marking it as expecting one\". The flag usage is not counted against maxLongBytes, so the Long text stays under its cap."
  - id: F5
    severity: NIT
    class: scope
    origin: lens:code-scope
    location: lymnet/peerservice/meeting.go:32
    summary: "The board entry's D3 asks for one function beside ReadMeetings that answers the machines a linked, mail-taking meeting reaches. The diff adds the per-meeting predicate Meeting.CarriesMail, so meetingOf and linkCarriedMachines each still read the record and match on their own; the rule itself is shared, as the record's D3 asks."
    fix: "Either accept the predicate as the one rule (it already meets the record's D3), or add `func MailMachines(meetings []Meeting) map[string]bool` beside ReadMeetings in lymnet/peerservice/meeting.go, returning the machines of the meetings for which CarriesMail holds. linkCarriedMachines in internal/slackengine/bridgeout.go would return it, and slackBridge.SendReady in internal/creelcli/slackbridge.go would check membership of machine. meetingOf still supplies the meeting that peerLinkStep needs."
---

### [BLOCKING] A refusal test hand-writes another module's error instead of provoking it

**Location:** `internal/creelcli/slackbridge_test.go#TestSlackBridge`, and `internal/creelcli/cli_test.go:354` (`readySlackBridge`)

**Issue:** In production, `newSlackBridge` fills the `peerDirs` seam with `netstate.PeerDirs`, a function from another module.
The row `AnUnreadableMeetingRecordIsRefusedNamingItsError` swaps in a closure that returns `errors.New("no peer link")`, and the row's assertion pins that made-up text.
`readySlackBridge` does the same with "the rig names no peer link".
`PATTERN-test-stand-ins` says that "An error of another module is provoked in the real module, through the state it reads".
It also allows a test to "make it unreadable", which is how this error should be provoked.
The acceptance criterion asks for a row "with a record that does not read", yet the `ReadMeetings` error path in `meetingOf` is never driven.
Returning a temporary directory is a path the code only passes on, and is allowed.
Hand-writing the error is not.
Every violation of a listed constraint is BLOCKING.

### [LOW] The orch role's Slack file still ties machine mail to the button

**Location:** `contracts/orchrole/role-slack.md:24`

**Issue:** The file says "Post to an orch on another machine with `lym creel post <machine>::<name> "<text>"` while your slack button is on."
After D1, the hub's orch or a beam's orch also posts with the button off, over a link that carries mail.
The record's D5 list does not name this file, and the sentence is still true for the Slack route.
That is why this stays LOW rather than the MEDIUM the lens proposed.
The file is still the one place in the orch role that tells an orch how to post across machines, and it repeats the wording D5 corrects.

### [LOW] The Across machines rule's Held by line omits creelcli

**Location:** `pattern/PATTERN-agent-addressing.md:28`

**Issue:** The rule now carries the link-route gate, which `TestSlackBridge` and the new `TestCreelCLI` row in `internal/creelcli` hold.
The Held by line names only `internal/creelengine` and `internal/slackengine`.

### [NIT] The post help no longer says --wait-reply marks the message as expecting a reply

**Location:** `internal/creelcli/cli.go:472`

**Issue:** Commit `d059b74ec` removed "--expect-reply marks the message as expecting a reply, as --wait-reply does."
What `--expect-reply` does is still stated in its flag usage at `cli.go:473`.
That `--wait-reply` marks the message the same way is now stated nowhere a caller would look.
Commit `62b5516da` kept the `--reply` command form, and the EXTERNAL rule and the exit codes are intact.
The rewrite was forced by the D5 sentence and `maxLongBytes` (`cmd/lym/clitree_test.go:167`), so it stays within the help-text scope.

### [NIT] D3's shared reader is a per-meeting predicate

**Location:** `lymnet/peerservice/meeting.go:32`

**Issue:** The board entry's Delivers line describes a function that answers the machines a link carries mail to.
The diff shares only the rule, `CarriesMail`, and the read-and-match is still written twice.
The record's D3, "The rule ... lives in one function, and both ... call it", is met, and so is its rationale that the gate and the relay cannot disagree.
This leaves only a shape difference from the entry's paraphrase.

## Rejected

- Correctness lens (no findings): agreed. I checked the namespace of the gate key myself. `postMachine` journals `ReceivingMachine: address.Machine`, a reply journals `original.SendingMachine`, and the relay hands over by `carried[message.ReceivingMachine]`, so the gate and the handover agree, renamed machines included. A name mismatch fails closed onto the Slack route.
- Merge danger (handler check): the two-way door holds. The diff changes no record format, since the meeting record is untouched and `lym peer list` gains output keys and no record. It deletes no data and pushes nothing outward. The blast radius `creel` is accepted: the `slackengine` change is an equivalent refactor, and `lym peer list` only gains fields.
- Focus entry 1, refusal text against D2/D4: `peerLinkStep` and `peerLinkWayForward` agree with each other and with D2/D4 for every state. Each named verb and field matches `internal/peercli/join.go`: `peer_service` is `not started`/`started`/`running`, and join and start refuse inside a tent. No finding.
- Focus entry 3, gate order: on the link route, `SendReady` reads the geometry, the shortname and the beams, never `ForwardingOn` or `RequireConfigured`. Every refusal on the Slack route wraps the Slack error with `%w` and adds the link step. No finding.
- Focus entry 7, `CarriesMail` and `lymnet`: it imports nothing new, and lym calls it through the API, so `PATTERN-network-module` holds. `meetings_error` keeps the list readable when the record fails to read. No finding.
