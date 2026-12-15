---
dispositions:
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed-differently
    reason: "D5's `port <origin>` clause names the policy file alone, not the per-mode source the fix proposed: `lym farm entry` runs only as a farm user's forced command, and no peer logs in to an own-user machine (D5, D6 Bound), so an own-user branch names a source for a command that never runs there. D7's keep-off source is per mode as proposed, since a server runs in both modes."
---

# Round 3 fixer-report

## Changes

- F7 (`_lym/discussion/decision-record.md`, D5):
  the sender's reverse forward names no listen host, in the form `-R <port>:<listener host>:<listener port>`, so `ssh` sends `localhost` and sshd matches `permitlisten="localhost:<port>"`.
  The forward command in `internal/gatecli/farmssh.go` changes to that form.
  The Bound cites the sshd(8) `permitlisten` entry of OpenSSH_10.2p1, and sshd_config(5) `GatewayPorts` for the loopback bind under the drop-in's `GatewayPorts no` (`internal/gatecli/farmssh.go:266`), which is where the server dials.
  The reviewer's unverified fact, the loopback bind, rests on that man page text; I ran no sshd.
- F8 (`_lym/discussion/decision-record.md`, D4, D5, D7):
  D4 states what the policy file holds: per peer its approval, accepted origins with their pinned ports, and the slot cap; per machine the serving switch and kept-off rows.
  Every `lym peer` verb that changes these rewrites the file, and on a farm-user machine the entry and the server read only that file.
  D7's keep-off records in both the D1 record and the policy file, and the server reads kept-off rows per mode.
  D5's `port` reads the policy file alone; this part is fixed differently, see the frontmatter.
  The reviewer's unverified fact, the farm user's lack of read right on the operator's state dir, rests on `standalonestate.UserStateDir` (`internal/standalonestate/standalonestate.go:155`), which derives the dir from the invoking user's home, and on D4's own reason for a separate directory.
- `_lym/discussion/support-log.md`: a Round 3 section with F7, F8 and the self-check.

## Self-check

- fix-consistency, LOW: the `port` clause named an own-user source for a command that runs only as the farm user. Fixed: the clause names the policy file alone.
- fix-way-forward, LOW: a `lym peer` verb run before the peer setup script made the policy directory had no stated outcome. Fixed: the verb records the change in the D1 record alone and names a run of the peer setup script. D5 also says the script writes the policy file from the D1 record.
- fix-way-forward, LOW: sshd refuses an earlier-build sender's `127.0.0.1` forward before the entry runs, and the record named no way forward for it. Fixed: D5 names installing this build's `lym`, D9.
- fix-claims: no findings.
- fix-proposal: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
