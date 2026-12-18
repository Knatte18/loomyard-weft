---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "The fourth D1 bullet now writes, with peerservice.RecordMeeting, a linked and mail-taking meeting for another machine only, and refuses the post with the Slack readiness refusal. A gate that ignores the machine opens on that record, so the row fails for it. The reply half has the refused twin, and the second D1 bullet words the no-meeting case as a record holding another machine's meeting. The bullet says the geometry and beams seams are the ones newSlackBridge fills over the rig's hubforge hub, so hubgeom.SlackGeometry stands and no hand-written slackengine.Geometry replaces it. The earlier unverified point holds: testmain sets XDG_CONFIG_HOME (internal/testkit/testmain/main.go:491), which SlackMachine reads, and the rig already builds CreelGeometry over the hub."
  - id: F2
    status: resolved
    answer: "D4 matches the code it relies on. runJoin reports not started when the record holds no start, and otherwise running or started from UnitStarts.PeerService (internal/peercli/join.go:60-73). UnitStarts.PeerService spawns without a lock check where no unit is usable or the unit is not loaded, so a running service reads started there (lymnet/farmserve/unitstarts.go:111-112). That is the disposition's reason for fixing it differently, and I accept it. join and start refuse inside a tent at the cited lines (join.go:30-33, start.go:95-97), and D4 and D2 both say the operator runs them. D4 sends a link shown not linked or not taking mail to D2's steps, and it no longer claims the first check clears a stale record. Both link.go sites that write a meeting are cited correctly (lymnet/peerservice/link.go:153-191, 221-234)."
  - id: F3
    status: resolved
    answer: "D1's Bound now gives the hour bound as the reason and drops the lock-probe reason. Bound and Open risks both name a lym peer revoke made while this machine's peer service is down. stillApproves is called only from writeLink, so only a running service ends a link on a withdrawn approval (link.go:304, 318, 353-362). No other code writes the meeting: RecordMeeting has no caller outside link.go, and no peercli or peerengine code touches a meeting."
  - id: F4
    status: resolved
    answer: "Every D2 step is one the operator can take and the orch may ask for. The record words each lym peer approve step as the operator's, at a terminal on the named machine, and the shellguard peer-grant row denies approve, keep-off and serve ... on (internal/shellguard/rows.go:413-415) but not join, start or list. The no-meeting bullet sends a machine that already approves to lym peer join, which names the peer service and the discovery or token-flow lack (joinLacks). The not-linked bullet starts this machine's own service through join and then start. The not-taking-mail bullet names both machines and the combined mail flag (link.go:172-173). A restart of a running service has no lym verb to name, and the bullet says so. The D2 criterion matches."
---

No new BLOCKING finding on a changed hunk.

## Rejected

- Round 2's changed hunks hold no BLOCKING defect against the code they cite.
  `cmd/lym/farm.go:44` hands every production peer service `creelcli.PeerMail{}`, so a nil `Mail` means a binary that predates peer mail, as D2's "update lym" step says.
- The fourth D1 bullet's single `TestCreelCLI` row holds four cases: a journaled post, a refused post, a journaled reply and a refused reply.
  Each case is an assertion in one row on the same rig, and test economy admits that.
- The D4 review bullet asks `lym peer list` to print `linked` and `mail` under `Review:`, though that is behavior a test could check.
  It names no test intent or tier, and the incremental round allows a new finding only at BLOCKING.
  A missing test for a single case is no finding under the rubric's Do-not-flag list.
