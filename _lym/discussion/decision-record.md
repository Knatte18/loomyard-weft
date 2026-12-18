## Goal

lym peer start, sshd's keys command, root steps run once and the restart after a reboot

Takes: The Sketch's decision record, lymnet-farm-layer's sshd container and farm-slots-from-approval's handoff with no count. Code facts the record does not state: today the peer setup script is renderSetupScript and writeSetupScript in peerengine setup.go (243, 104) and writes setup-applied (lymdirs.PeerSetupAppliedName, read by peercli setupNote at verbs.go:61); the hub side renders lymfarm-setup.cmd in gatecli farmssh.go:289 and writes it in farmmachine.go:77; Approve, pinHubs, Revoke and withRevokedPorts sit in peerengine record.go (120-204, 265-304, 322-354, 355); the policy is written by policy.go:92 writePolicy and read by :55 ReadPolicy under lymdirs.FarmPolicyDir; the forward word is peerengine.EntryForward, served in farmserve entry.go:53; peercli's verbs are runOffer, runApprove, runRevoke, runKeepOff and runServe in verbs.go, refuseGrant at :39-50; the own-user server starts in machinecli farmserver.go:40-73 from start.go:176.
Delivers: D8 whole: the keys farm mode and its root-owned wrapper, the Match User drop-in, the policy with each peer's public key in the operator-owned policy directory written by approve, revoke, serve and keep-off, the record-to-policy sync by `lym peer start` and the peer service, parked ports by boot with the setup record, a key change revoking the old key's ports, the forward word's minute recheck, an empty root-owned authorized_keys. D9 whole: both root steps written by the farm machine's own lym, lym-farm-setup.cmd with no hub data and the hub side no longer writing it, the peer setup script installing lym and checking the keys mode before the drop-in, the setup revision under a new file name with its boot, reruns only for a new revision, a package or a port. D10 whole: the logon task, the systemd user units and lingering, starts through a unit once one exists, the own-user server's restart policy and exit statuses. D11 whole: `lym peer start` with its modes, ports and WSL exception, and `lym machine start` starting the peer service once peer start did. The peer service as a long-lived lym farm mode with its unit and its D8 policy sync; discovery, offers, release carrying and the hub facts reader are peer-service-pairing's, which adds them to this mode. D12's offer SSH destination clause (login user, tailnet address when known, D11's port, and `lym peer offer` with no --ssh), which D11's criterion reads. D18's step for docs/gate-farm.md's sections this part makes stale: the setup reruns per approval, the hub-side Windows script and the start by hand.
Exports: The keys farm mode, run by sshd through the wrapper the peer setup script writes in this part; the peer service farm mode, started by `lym peer start`, `lym machine start` and the units in this part; `lym peer start`, a cobra command of peercli run by the Windows script's last step in this part; the setup record and the parked-port entry with boot, read by the keys mode, approve and peer start in this part.

## Scope

The part changes these packages:

- lymnet (about 2600 changed lines)
- internal/peercli (about 700 changed lines)
- internal/machinecli (about 250 changed lines)
- internal/gatecli (about 200 changed lines)
- cmd/lym (about 150 changed lines)
- internal/lymdirs (about 30 changed lines)
- docs (about 150 changed lines)

## Decisions

### D8 — sshd asks lym for the farm user's keys

On a farm-user machine, the root step writes sshd's drop-in with `AuthorizedKeysCommand` inside a `Match User` block for the farm user alone.
`AuthorizedKeysCommandUser` there is the farm user, so sshd never runs the farm user's `lym` as root.
The command is a root-owned wrapper on a root-owned path that the root step writes.
The wrapper exits with no output unless its login-user argument is the farm user, and only then runs the farm user's `lym` in a new farm mode that prints the key lines.
It prints a line only for each peer the policy approves:
`restrict`, the peer's `permitlisten` ports and the forced command `lym farm entry <peer>`, as the peer setup script writes them today.
Each policy peer gains its public key, so the policy is the one source the keys mode reads.
The policy is thereby the farm account's login allow-list, and only the operator's user may write it.
It lives in a directory the root step gives to the operator, readable by the farm user;
`lym peer approve`, `revoke`, `serve` and `keep-off` write it there directly.
A machine whose root step never ran has no policy directory: the change stays in the peer record,
and the verb names `lym peer start`, which writes the current root-step scripts and prints their commands.
The peer service and `lym peer start` write the policy from the record whenever the two differ,
so a change made before the root step reaches the policy once the directory exists.
A revoke or a narrowing approval parks the dropped ports: they stay out of a new approval
until no connection that authenticated with the revoked key can still hold them.
An approval that changes an approved peer's public key revokes the old key:
it parks all the peer's earlier ports, and the peer gets new ports for every hub it approves, the unchanged origins included.
sshd applies `permitlisten` when a forward is requested, and a client that opens no session, as `ssh -N -R` does, runs no forced command,
so such a connection keeps its listener while it lasts, whatever the policy says later.
The parked entry records the boot it was made in, read from `/proc/sys/kernel/random/boot_id`, and carries no setup revision,
since no revoke or approval raises one (D9).
Every run of the peer setup script records the boot it ran in beside the revision D9 names.
An entry is freed once that recorded revision is the drop-in's or later and the current boot differs from both the entry's boot and the root step's:
a boot ends every connection, and before the drop-in's root step the `authorized_keys` an older root step wrote still lets the revoked key log in.
An entry an earlier build wrote records no boot, and is freed by the same rule with only the root step's boot to differ from.
The old setup-applied file and the entries' setup revisions are no longer read.
When no port is left free, the refusal names the steps that free parked ports:
where the drop-in's root step has not run, `lym peer start` and the root step it prints, then a reboot;
elsewhere a reboot of the farm machine, or `wsl --shutdown` on the Windows host of a WSL farm.
The entry's `forward` word, which reads the policy once today, rechecks it each minute and ends when the peer's ports there changed,
so a revoked peer's forward session ends within a minute; its ports stay parked all the same.
The root step leaves the farm user's `authorized_keys` empty and root-owned.
Own-user mode keeps writing its link line into the operator's own `authorized_keys`, which needs no root.

Bound: the farm user's `lym` decides which keys may log in as the farm user and no other account,
since sshd asks the command for that user alone and the wrapper checks the user again.
A compromised farm user can make its `lym` print any key line, without `restrict` or the forced command included, for its own account alone.
That is accepted: it already holds that account's shell and network,
and it owns its home directory, so today it can put another `.ssh` in place of the root-owned one.
The farm user cannot write the policy.
A parked port waits for the farm machine's next boot after its revoke and after the drop-in's root step;
a later rerun of a root step records its own boot, which only parks a port longer.
A key that a new approval replaced holds no port the new approval uses, since its ports are parked as a revoke's are.

Rationale: the entry asks that a new peer need no root step.
sshd(8) describes `permitlisten` as limiting "remote port forwarding with the ssh(1) -R option";
that sshd keeps a forward it granted after the keys command stops printing the key follows from that per-request check and was not run here.
That `wsl --shutdown` gives the distribution a new boot id rests on WSL 2 restarting its VM's kernel, and was not run here either.
Today `Approve` in `internal/peerengine/record.go` overwrites a peer's public key, and `pinHubs` keeps each unchanged origin's port,
so without the key rule the old key's holder would keep listening on the port the farm dials.
sshd(8) runs `AuthorizedKeysCommand` as `AuthorizedKeysCommandUser` and requires the command's path to be root-owned and not group or world-writable,
which D6's experiment showed it enforces; sshd_config(5) lets a `Match User` block set both keys.

### D9 — Root steps run once per machine, and never run the farm user's binary

A machine's root steps are the Windows farm setup script and the peer setup script in the distribution.
The farm machine's own `lym` writes both, and the hub side stops writing the Windows script.
The Windows script carries no hub data, is named `lym-farm-setup.cmd` so an older script's task cleanup never matches it,
and is reached from Windows at the distribution's `\\wsl.localhost\<distro>\…` path; `lym peer start` also prints it.
Its last step runs `lym peer start` in the distribution as the operator's user, which takes up the farm user it made (D11).
The peer setup script installs the operator's `lym` as the farm user's server, checks as the farm user that its keys mode answers,
and only then writes D8's drop-in, so a farm user's `lym` without the keys mode never locks the peers out.
The keys mode fails that check when a policy peer has no public key, and the refusal names `lym peer start`, which writes the policy anew.
The peer setup script carries the sshd port, but neither the policy nor any key.
Each script records the revision it carries; a `lym` whose setup needs a later revision names `lym peer start`,
which writes the scripts anew at that revision and prints the command of each one to run.
The revision rises only when a root step itself changes, never for an approve, revoke, keep-off or serve.
It is recorded under a new file name, since the file today's script writes counts those changes too and may hold a higher number;
the peer setup script records beside it the boot it ran in, which D8's parked ports read.
A script reruns only for a new revision, for an approved package the machine lacks and for a changed SSH port.
A changed port reruns both, since sshd's drop-in and the Windows port proxy each hold it.
The OS packages a hub needs are shown in the approval (D13), which the operator accepts with the same yes.
The listener's `packages` word stays the way a hub learns that the farm machine lacks one; its line names the farm machine's root step.
A root step never executes a file the farm user can write.

Bound: a package a hub adds after approval waits for that hub's next approval and the next root step.

Rationale: the seen setup copied the Windows script from the hub machine, and a stale copy still wrote the old SSH setup.
Root in the farm's distribution reaches the Windows host's files, so the farm user's `lym` running as root would undo PATTERN-gate-farm's never-root clause.
Microsoft's WSL documentation, "Working across file systems", names `\\wsl.localhost\<distro>` as the Windows path to a distribution's files;
the `[automount]` and `[interop]` keys of wsl.conf govern Windows drives in Linux and Windows programs started from Linux, not that path.

### D10 — A farm comes back after a reboot

On Windows, the farm setup script registers one scheduled task, `lym farm logon`, at the operator's logon, run with highest privileges.
The task opens the minimized `lymfarm SSH` window that keeps the distribution running,
points the SSH port and the discovery port (D12) at WSL's current NAT address, and refreshes their firewall rules.
The SSH port keeps today's listen address, every address of the host.
The discovery port listens on the host's tailnet address alone, read from the host's `tailscale`, with its firewall rule scoped to that address;
after the SSH port is up, the task retries that read for up to ten minutes, and skips it on a host with no `tailscale`.
It runs nothing inside the distribution as root.
The farm setup script, which runs as administrator, registers the task and then runs the task's steps once itself.
The task is registered through PowerShell's `Register-ScheduledTask`, with the operator's logon as trigger and an interactive principal.
On a Linux machine with systemd, `lym peer start` writes and enables a user unit for the peer service and, in own-user mode, one for the farm server,
and enables lingering for the operator's user.
Once a unit exists, `lym peer start` and `lym machine start` start that process only through it.
The peer service's unit has `Restart=always`.
The own-user farm server's unit has `Restart=on-failure`, which covers a crash,
and `RestartPreventExitStatus=` naming the exit statuses of a failed start probe and of a server already running.
That server never drains for another: an own-user start reads no pairing and hands none over.
It takes a new `lym` as today, by replacing its own process with the installed one, so the unit's main process stays.
Where an own-user server started before the unit existed still serves, `lym peer start` enables the unit without starting it and says so;
the unit takes over at the next boot, or at the next `lym machine start` once that server has ended.
A farm user's server comes back as today: the first gate call that finds no farm connected starts it over SSH.

Bound: a Windows farm that reboots to the sign-in screen serves nothing until the operator signs in.
Whether the logon task sets the port proxy with no prompt is unobserved.
Where it cannot, whether the task fails to start or its netsh step is refused, a hub's farm call finds the farm unreachable that boot,
until the operator runs `lym-farm-setup.cmd` again as administrator, which runs the task's steps once itself.
A machine where lingering is refused names `loginctl enable-linger <user>` as a root step, once.
The units' processes run outside every lym session's memory caps, like lym's other machine-wide processes, and bound themselves as the farm server does.

Rationale: the seen setup needed the farm started by hand after a reboot; nothing in lym starts it today.
The setup script points the port at the address it read, so the proxy must be refreshed at each logon:
Microsoft's "Comparing WSL Versions" gives WSL 2 "a unique IP address that will change on restart".
Microsoft's `Principal.LogonType` page says an interactive-token task runs "only in an existing interactive session",
and that the password logon type needs its password at registration;
`schtasks /create` is not used, since its page says it always prompts for a password unless given one.
`New-ScheduledTaskPrincipal`'s page gives `-RunLevel Highest` as running with the highest privileges.
That such a task sets the port proxy with no prompt is inferred from those pages, not observed; the live trial checks it.
Today's setup script already runs `netsh interface portproxy` elevated, with a given `listenaddress`.
systemd.service(5) of systemd 259 on this machine lists `always` and `on-failure` among `Restart=`'s values,
and says `RestartPreventExitStatus=` takes exit statuses "that, when returned by the main service process, will prevent automatic service restarts,
regardless of the restart setting configured with Restart=".
Lingering for one's own user needs no root by default:
logind's polkit action `org.freedesktop.login1.set-self-linger` defaults to `yes` in systemd 259 on this machine.

### D11 — `lym peer start` is the one start step

`lym peer start` readies a machine to link and serve:
on its first run it records the serving mode, own-user when the machine has no farm user and farm-user otherwise;
it writes the restart of D10, starts the peer service and, in own-user mode, the farm server, which runs its start probes.
A WSL distribution with neither a farm user nor a recorded mode is the exception:
the run records no mode, starts nothing and prints the Windows script as the missing root step,
whose last step runs `lym peer start` again, now with the farm user in place.
An operator who wants no farm user there records own-user mode first with `lym peer serve on --own-user`.
Such a distribution, one that only sends included, keeps the token flow, since only the Windows script proxies the discovery port.
Each run records the SSH port this machine's offers name: the port `--ssh-port` gives, else the one the peer record names,
else 2222 in a WSL distribution with a farm user, or with neither a farm user nor a recorded mode, where the Windows port proxy carries it,
and 22 on any other machine, farm-user or not, since the drop-in's `Port` line replaces sshd's default of 22.
On a farm-user machine it then writes the peer setup script, which needs that port and no host.
It prints each root step the machine still lacks with its command, and nothing else to do.
Run again, it changes nothing that already holds, and it never changes a recorded serving mode or a `serve off`.
It runs under a strand, so an orch can take it, and refuses inside a tent.
`lym machine start` starts the peer service too once a `lym peer start` has started it, which the exception's run does not.

Bound: it grants nothing: no peer, hub or slot comes from it.
The discovery port it opens is reached as D12's bound states.
Under a strand, a first run may record the serving mode and the SSH port, write and enable the units, enable lingering,
and start the peer service and the own-user farm server, which serves no peer until the operator approves one.
A later run under a strand starts only what the record allows.

Rationale: the entry asks for one start step and lets the orchs start the farm.

### Added after Discussion (arbiter, 2026-12-16): creel's machine mail stays on its Slack relay in this task (F14)

Decision: creel's machine mail does not move onto peer links in this task. The network module is built so that it can become a consumer later: a link carries consumer channels by name, as D2 says, and this task adds no mail channel and changes no creel code. In Scope, under Out, the line "Moving creel's machine mail onto peer links; see Open risks." becomes "Moving creel's machine mail onto peer links: a later consumer of the network module, which D2's named channels admit." Under Open risks, the line that begins "The parent's decision names creel's machine mail as a consumer of the network module" is removed.

Rationale: The board entry asks for the module and for joining a farm peer, and nowhere asks for creel's mail to change transport; it has the orchs use creel as it is. The record's Scope already lists the move under Out. The parent's decision in creel mail #8728 lists what the module holds, and machine mail is not in that list: it is named as a consumer beside the farm, which D2's named channels allow. Moving it here would widen the task's scope.

### Added after Discussion (parent, 2026-12-16): F15: later root steps on a farm machine

Decision: Accept D9 as written: the entry's at most once means never for a new peer or a changed approval; a root step runs again only for a package a hub adds after approval, a changed SSH port, or a later lym whose root step changed. Remove the Open risks line that begins 'The entry says root steps run at most once per machine'.

Rationale: Installing an OS package needs root, and PATTERN-gate-farm keeps root out of lym's hands on the farm; a farm lacking a package still serves and names it.

## Constraints

- PATTERN-gate-farm's sandbox, never-root and both-sides-approve clauses keep holding; D8's keys command, which sshd runs as the farm user and never as root, and D9's root steps state how.
- PATTERN-lym-release holds on every channel a release travels, the peer service's included (D16).
- PATTERN-cli-cobra: `lym peer start` and `lym peer join` are cobra commands of `internal/peercli`; the peer service and the keys command are `lym farm` modes run ahead of the root.
- PATTERN-config-layers: `gate.farm.slots` leaves through a move table entry, never by a silent drop.

## Auto-mode assumptions

- D6: the entry's container is read as an unprivileged namespace container.
- D12: a machine that only serves finds peers through the peer service in place of an orch.
- D10: the Windows restart is a task at the operator's logon.
- D14: a farm server's pool is the sum of its peers' caps.
- D9, D13: a hub's OS packages are approved with the hub.

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - docs-claim-script-installs-language-packages (class consistency, severity MEDIUM, open in rounds 1)
  - keeplinger-fails-for-unlogged-nonlingering-user (class design, severity MEDIUM, open in rounds 1)
  - ownuser-walkthrough-missing-peer-start (class consistency, severity MEDIUM, open in rounds 1)
  - ownuser-wsl-told-it-lacks-windows-script (class design, severity MEDIUM, open in rounds 1)
  - powershell51-tailscale-stderr-ends-retry (class design, severity MEDIUM, open in rounds 1)
  - setup-order-offer-before-peer-start (class design, severity MEDIUM, open in rounds 1)
  - windows-script-path-not-printed (class design, severity MEDIUM, open in rounds 1)
  - windows-script-test-checks-dropped (class consistency, severity MEDIUM, open in rounds 1)
  - wsl-shutdown-way-forward-leaves-farm-down (class design, severity MEDIUM, open in rounds 1)
  - wsl-undetected-without-distro-env (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria

- D6, D8: a `tier1` test logs in to the container's sshd as an approved peer through the keys command and reaches the entry's word `forward`;
  a key the policy does not approve, a revoked peer and a login as another user are refused.
  The keys command runs as the farm user, and each line it prints carries `restrict`, the peer's `permitlisten` ports and the forced command.
- D8, D9: an approval on a farm-user machine writes the policy with the peer's public key, rewrites no `authorized_keys` and no setup script,
  and raises no setup revision, as a revoke, keep-off or serve raises none;
  a revoke keeps its ports out of a new approval until the boot, read from a boot id file the test gives,
  differs from the revoke's and from the applied root step's, and on a machine whose root step predates the drop-in until that root step has run;
  a revoked peer that holds an `ssh -N -R` connection open to the container's sshd keeps its port out of a new approval;
  a peer approved again with a new key gets other ports than those the old key's `ssh -N -R` connection holds;
  an entry an earlier build wrote is freed once the drop-in's root step ran and the boot changed since;
  an open `forward` of a revoked peer ends at its next policy recheck; `tier1`.
- D8: a change recorded before the policy directory exists reaches the policy once it does; `tier1`.
- D9: the rendered peer setup script holds no policy and no peer key, installs the farm user's `lym` and checks its keys mode before it writes the drop-in, and never executes a path under the farm user's install directory as root; `tier0`.
- D9, D10: the rendered Windows script holds no hub origin or package, registers the one logon task, ends by running `lym peer start` as the operator's user, removes the tasks earlier setups registered, and its logon task repoints both ports, the discovery port on the tailnet address alone, and runs nothing in the distribution as root; `tier0`.
- D9: a `lym` whose needed setup revision is above the applied one, or whose SSH port differs from the applied one, names `lym peer start`, which prints each root step to run; `tier0`.
- D10, D11: `lym peer start` on a systemd machine writes and enables the units once, with D10's restart policies,
  and changes nothing on a second run, against a recorded `systemctl` boundary;
  it refuses inside a tent, runs under a strand, never changes a recorded mode or `serve off`, and prints the missing root steps; `tier1`.
- D10: beside an own-user server started outside the unit, `lym peer start` enables the unit and does not start it; `tier1`.
- D11: on a farm-user machine, after `lym peer start` the offer names the farm user and the SSH port and the peer setup script is written;
  with no port given, a farm-user machine off WSL records port 22 and one in a WSL distribution records 2222;
  on a WSL distribution with no farm user the first run records port 2222 and no mode, starts nothing and names the Windows script,
  and the next run, with the farm user in place, records farm-user mode and keeps that port; `tier1`.
