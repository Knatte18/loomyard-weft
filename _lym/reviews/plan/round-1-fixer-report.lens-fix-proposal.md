```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal lens, challenging the review's proposals as carried into the cards. I found two cases.

**1. MEDIUM. Card 8 `UnitStarts` order and card 12's `Outside` detail (from the F3 proposal): a machine with no unit is now reported as "outside its unit".**
- Card 8 puts "a unit not active while `ownUserServes` reads a server reads `Running` and `Outside`" before "a unit not loaded starts directly".
- So on a machine that never ran `lym peer start`, a server started by an earlier `lym machine start` reads `Outside` on the next `lym machine start`.
- Card 12 then tells the operator to `kill <pid>` that healthy server, and says "its unit stays enabled and not started". No unit exists there.
- This contradicts card 12's ImpactSummary: "its farm-server rule is unchanged where no unit exists". Today the direct spawn reports plain `running` through `RunningExit` (`internal/machinecli/farmserver.go:128-129`).
- F3's proposal asked for the check only "before a unit start".
- The direct path also now trusts the pid file before the server's lock. A stale `lymfarm.pid` whose pid was reused after a reboot blocks a start that the lock would have allowed, and the detail says to kill an unrelated process.
- `PeerService` has the same ordering ("on every path but an active unit"), so a service on a machine with no unit also reads `Outside`, and card 12 says "the unit takes over at the next boot".
- Change: apply the `Outside` checks only to a loaded unit that is not active. A unit not loaded, or a machine not `Booted`, starts directly as before.

**2. MEDIUM. Card 9 `storeSetupDestination` and card 11 (the F2 proposal): an upgraded record can silently move the sshd port.**
- Take a record from an earlier build: `SSH: ssh://lymfarm@home.lan:2200`, no `SSHPort`.
- Before any `lym peer start`, the operator runs `lym peer offer x --ssh ssh://lymfarm@home.lan:22`.
- Card 11 refuses only a port "other than the record's `SSHPort`". None is recorded, so the offer passes.
- Card 9 then records `SSHPort` 22 from the new destination and overwrites `SSH`.
- The next `Start` takes the recorded `SSHPort` first, so 2200 is lost. That defeats card 9's own rule, "so an upgraded machine keeps the port its peers' `gate.farm.ssh` names".
- Card 11 also now removes the port-moved note, so nothing tells the operator that earlier peers need a fresh offer.
- Change: when `SSHPort` is empty and `Record.SSH` holds a usable port, `storeSetupDestination` records that old port as `SSHPort` first. Card 11's other-port refusal then applies.

The proposals for F4 to F9, as carried out, gave me no breaking case.

Tool calls: none.
