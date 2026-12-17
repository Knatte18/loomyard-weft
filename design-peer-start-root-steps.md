# lym peer start, sshd's keys command, root steps run once and the restart after a reboot

`peer-start-root-steps` · Task · feature, farm, cwd, docs

Decision record: [Sketch](decision-peer-start-root-steps.md)

Depends on: [`farm-slots-from-approval`](design-farm-slots-from-approval.md), [`farm-boot-restart`](design-farm-boot-restart.md)

Filed from the Sketch `farm-own-boundary`.

Takes: The Sketch's decision record, lymnet-farm-layer's sshd container and farm-slots-from-approval's handoff with no count. Code facts the record does not state: today the peer setup script is renderSetupScript and writeSetupScript in peerengine setup.go (243, 104) and writes setup-applied (lymdirs.PeerSetupAppliedName, read by peercli setupNote at verbs.go:61); the hub side renders lymfarm-setup.cmd in gatecli farmssh.go:289 and writes it in farmmachine.go:77; Approve, pinHubs, Revoke and withRevokedPorts sit in peerengine record.go (120-204, 265-304, 322-354, 355); the policy is written by policy.go:92 writePolicy and read by :55 ReadPolicy under lymdirs.FarmPolicyDir; the forward word is peerengine.EntryForward, served in farmserve entry.go:53; peercli's verbs are runOffer, runApprove, runRevoke, runKeepOff and runServe in verbs.go, refuseGrant at :39-50; the own-user server starts in machinecli farmserver.go:40-73 from start.go:176.
Delivers: D8 whole: the keys farm mode and its root-owned wrapper, the Match User drop-in, the policy with each peer's public key in the operator-owned policy directory written by approve, revoke, serve and keep-off, the record-to-policy sync by `lym peer start` and the peer service, parked ports by boot with the setup record, a key change revoking the old key's ports, the forward word's minute recheck, an empty root-owned authorized_keys. D9 whole: both root steps written by the farm machine's own lym, lym-farm-setup.cmd with no hub data and the hub side no longer writing it, the peer setup script installing lym and checking the keys mode before the drop-in, the setup revision under a new file name with its boot, reruns only for a new revision, a package or a port. D10 whole: the logon task, the systemd user units and lingering, starts through a unit once one exists, the own-user server's restart policy and exit statuses. D11 whole: `lym peer start` with its modes, ports and WSL exception, and `lym machine start` starting the peer service once peer start did. The peer service as a long-lived lym farm mode with its unit and its D8 policy sync; discovery, offers, release carrying and the hub facts reader are peer-service-pairing's, which adds them to this mode. D12's offer SSH destination clause (login user, tailnet address when known, D11's port, and `lym peer offer` with no --ssh), which D11's criterion reads. D18's step for docs/gate-farm.md's sections this part makes stale: the setup reruns per approval, the hub-side Windows script and the start by hand.
Exports: The keys farm mode, run by sshd through the wrapper the peer setup script writes in this part; the peer service farm mode, started by `lym peer start`, `lym machine start` and the units in this part; `lym peer start`, a cobra command of peercli run by the Windows script's last step in this part; the setup record and the parked-port entry with boot, read by the keys mode, approve and peer start in this part.

The part changes these packages:

- lymnet (about 2600 changed lines)
- internal/peercli (about 700 changed lines)
- internal/machinecli (about 250 changed lines)
- internal/gatecli (about 200 changed lines)
- cmd/lym (about 150 changed lines)
- internal/lymdirs (about 30 changed lines)
- docs (about 150 changed lines)
