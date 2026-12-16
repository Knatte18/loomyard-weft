---
dispositions:
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
  - id: F22
    disposition: fixed
  - id: F23
    disposition: fixed-differently
    reason: "F20's fix parks a revoked port until a boot, so a revision stamp alone no longer decides when an entry is freed. The entry now records the boot it was made in and no setup revision. It is freed once the new revision file D9 names has reached the drop-in's revision and the current boot differs from both the entry's boot and the boot the root step recorded beside that revision. An entry an earlier build wrote is freed by the same rule. The old setup-applied file is no longer read, so no entry depends on a file nothing writes."
  - id: F24
    disposition: fixed
  - id: F25
    disposition: fixed
---

# Round 2 fixer-report

## Changes

All changes are in `_lym/discussion/decision-record.md` unless named otherwise.

- **F19**, option (a). D3 now has a hub facts reader stand-in in the module's test support, which returns only its named fact sets.
  A contract test in lym builds `hubforge` hubs for each named set and checks that lym's reader, built on `hubregistry` and `configengine`, returns that set.
  D3's Rationale names both stand-ins, and so does the D3 tier1 criterion.
  The `PATTERN-test-stand-ins` bullet now excepts "`lymnet`'s contract-tested job and hub-facts stand-ins".
  It reads "drive that module or move the test" so that it stays within the 280-rune cap.
- **F20**. D8 no longer frees a revoked port at once.
  A revoked or narrowed port stays parked until the farm machine has booted since the revoke, and since the run of the drop-in's root step.
  The boot is read from `/proc/sys/kernel/random/boot_id`, and D3 hands the module that file's path.
  D8 states why: sshd checks `permitlisten` only when a forward is requested, and with `ssh -N -R` no forced command runs.
  D8 marks as unverified that sshd keeps a forward it has already granted, and that `wsl --shutdown` gives a new boot id.
  When no port is free, the refusal names its steps: `lym peer start` and the root step it prints, then a reboot, where the drop-in's root step has not run; otherwise a reboot or `wsl --shutdown`.
  D8's Bound adds the wait for the next boot.
  The D8/D9 tier1 criterion now covers three cases: parking until the boot changes (against a boot id file the test gives), a held `ssh -N -R` connection, and an entry written by an earlier build.
- **F21**, first option. D11 now defaults the recorded port to 2222 only in a WSL distribution (with a farm user, or with neither a farm user nor a mode), and to 22 everywhere else.
  The "exception's run records it as for a farm-user machine" sentence is gone.
  The D11 criterion checks 22 off WSL and 2222 in WSL, and its WSL exception row now reads "port 2222".
- **F22**. D4 splits the test support into two packages.
  The plain test-support package stays under the `os/exec` ban.
  The starter package alone starts helper roles, `sshd`, `newuidmap` and `newgidmap`, and no other test-support package imports it.
  D5 places the moved farmkit and releasekit support in the plain package. D6 runs sshd from the starter package.
  D7 states the ban, the exemption and the scan on imports of the starter package.
  The D4/D7 tier0 criterion now fails on an `os/exec` import in the plain package.
- **F23**. Fixed differently; see the frontmatter. D9 says the peer setup script records its boot beside its revision.
- **F24**.
  - D12 now settles the tagged-machine facts from Tailscale's source at v1.106.4, read on GitHub.
    `ipnstate.PeerStatus.Tags` marks a tagged node, and `PeerStatus.IsTagged` tests it.
    `tailcfg.Node.User` is quoted as the user who created the node, which under ACL tags "doesn't reflect the ACL identity that the node is running as".
  - The claim that tagged machines share a user was not found in that source, so it is gone. Discovery now reads `Self.Tags` and `Peer[].Tags`, and neither dials nor answers a tagged peer. The D12 tier0 criterion refuses a tagged peer.
  - D10 now names `RestartPreventExitStatus=` and cites systemd.service(5) of systemd 259 on this machine.
  - The promptless port proxy stays unobserved, since no Windows run is at hand. D10 now says the setup script runs the task's steps once itself.
    D10's Bound says what the operator sees when the task cannot set the proxy (a hub's farm call finds the farm unreachable), and what to do: run `lym-farm-setup.cmd` again as administrator.
- **F25**, first option. In D12 an expired offer now keeps its key, as a pushed-out offer does; only the 256-key bound removes a marked key. The D12 tier0 criterion matches.
- Outside the findings, the review's prior entries for F14 and F15 note that their added entries had not yet been applied. Scope's Out line now uses the F14 entry's wording, and both Open risks lines are removed.
- `_lym/discussion/support-log.md`: a Round 2 entry names the sources, and Q12 is now resolved by the F14 entry.
- `lym loom validate-discussion` returns `ok: true`.

## Self-check

- fix-consistency, LOW, Q12 in the support log was stale after F14 was applied: fixed.
- fix-consistency, LOW, the D11 criterion still said "the farm-user port": fixed; it now reads "port 2222".
- fix-consistency and fix-proposal, LOW, the shortened stand-ins bullet dropped "move the test": fixed; it now reads "drive that module or move the test".
- fix-claims and fix-proposal, MEDIUM, merged: the D10 way forward rested on the setup script pointing both ports, and on netsh's refusal showing in the window. Fixed: D10 says the setup script runs the task's steps once itself, and the Bound names the unreachable farm as the sign the operator sees.
- fix-claims, LOW, `wsl --shutdown` giving a new boot id was not marked unverified: fixed in D8's Rationale.
- fix-claims, LOW, the claim that the status JSON omits an empty `Tags`: fixed; discovery takes an absent or empty list as untagged.
- fix-way-forward, MEDIUM, the reboot refusal frees nothing where the drop-in's root step has not run: fixed; the refusal names `lym peer start` and its root step first there.
- fix-way-forward, LOW, the boot id seam was unnamed: fixed; D3 hands the module the boot id file's path.
- fix-proposal, LOW, the hub-facts stand-in only echoed the test's input: fixed; it returns only named fact sets, and the contract test checks each one against lym's reader.

Every fork returned a report. No fork created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Rulings

None reached this round.
