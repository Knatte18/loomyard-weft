---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/creelcli/cli.go:371
    summary: "The help of lym creel post still names one of the operator's own machines, osl-1046, which the record's D2 criterion rules out."
    fix: "In the Long text of the post command, replace osl-1046::ly:orch with laptop::ly:orch, the neutral name the diff uses in internal/slackcli/cli.go. Change nothing else in the text."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-affected-set
    location: lymnet/peerservice/meeting_integration_test.go:955
    summary: "TestJoinedMachinesLinkAndNoOtherDoes no longer asserts that a hub that does not name the peer gets no farm connection, and no Loosened-Check trailer in the range names the test."
    fix: "Leave the test as it is and defer this finding to the run's parent. D12 removes the peer list, so the dropped assertion has no behaviour left to hold, and no reachable figure measures its cause. The parent decides whether the removal stands without a trailer."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/dobbyengine/template.yaml:15
    summary: "The shipped gate_host text and two comments still speak of a listed peer, though no key lists peers any more."
    fix: "In internal/dobbyengine/template.yaml, in the gate_host comment, change 'a connected listed peer alone' to 'a connected linked peer alone' and 'every listed peer lacks' to 'every live peer lacks'. In internal/beamsetting/beamsetting.go, make the same two changes in the comment of GateHostFarm (lines 138 and 142). In internal/peercli/doc.go:80, change 'or no linked, live peer is listed for it' to 'or no linked peer runs tier runs for this machine'."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/configengine/config.go:355
    summary: "A file that holds a kept retired key beside another unknown key gets a warning whose reconcile command also removes the kept key, against D12's rule that the hub's file keeps it for an older build."
    fix: "In warnUnknownKeys, compare the number of pruned paths before and after the call of warnKeptRetiredKeys. When it dropped any, build the generic warning's way forward from the unknown keys left, as one lym config <module> --layer <layer> command with one --unset <path> per key, from the hub's prime worktree, and for LayerWorktree the same command without --layer in this worktree. Otherwise keep the reconcile command. The --unset flag is repeatable (internal/configcli/configcli.go:724). In TestLoadConfig_DropsIgnoredEntriesWithAWarning, extend the retired farm keys subtest, whose file already holds guard_tier, to assert that the warnings name --unset guard_tier and no lym config reconcile. Also correct the warnUnknownKeys comment, and add to the KeptRetiredKeys sentence in pattern/PATTERN-config-layers.md that the operator's own lym config reconcile --apply still prunes such a key."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubview/farm.go:272
    summary: "connectedRow gives any connected farm to the hub's one paired machine without comparing names, so an own-user farm's slots and holders can show under another machine."
    fix: "In connectedRow, delete the paired slice and the len(paired) == 1 shortcut, so the final slices.IndexFunc, which requires Paired and an equal name, decides alone. Drop the comment sentence about a hub with one paired machine and say that the farm is matched by its machine name. An unmatched farm then shows through the existing Elsewhere fields. Unverified: no row of TestFarmPanel gives a connected queue, and I did not read every hub view integration test for a fixture whose farm host differs from its paired machine's name; correct such a fixture's name if one fails."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmmachine.go:398
    summary: "Moving a farm machine's directory while a run waits for its throttle slot makes that run's next lock try fail on a missing directory, so its farm request errors although the throttle still holds."
    fix: "Before os.Rename in adoptFarmMachineDir, try the slot lock of the old directory with lock.TryAcquireWriteLock(filepath.Join(machine.dir, lymdirs.FarmThrottleSlotLockName)), and release it after the rename. When the lock is held by another run, do not rename, and have adoptFarmMachineDir report that, so recordFarmMachines skips updateFarmMachine for that peer and a later gate call moves the directory. Skipping the update matters, since it would create the target directory and make every later rename fail. The old record keeps naming the destination, so hubThrottle still finds the throttle for the hubs it lists. Log a lock error as the rename error is logged, and leave the directory in place. Import internal/lock in the file. A new test is not needed."
  - id: F7
    severity: LOW
    class: consistency
    origin: handler
    location: docs/gate-farm.md:950
    summary: "The guide now covers farms that serve as the operator's own user, but its throttle section does not say that such a farm takes no throttle."
    fix: "In the section Throttling a farm machine for a while, after the paragraph that says how the farm machine is named, add one sentence: a farm machine that serves as the operator's own user takes no throttle and is not listed, and lym peer slots on that machine lowers its run slots instead. The code states the limit in the comment of farmThrottle in internal/gatecli/farmthrottle.go, and recordFarmMachines writes no record for a peer with no destination."
  - id: F8
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/gateslot/reinterpret.go:561
    summary: "A farm.enabled that is an environment marker does not decode as a bool, so the hub gets no mail while its reinterpretation marker is still written."
    fix: "In FlagFarmEnabledEveryFarm, decode enabled as a yaml.Node. Return nothing flagged when it is absent, null or a bool that is false. For true, keep the present line. For a value that is no bool, flag a line that quotes the value and says that when it resolves to true the hub's code may go to every farm that serves this machine, with the same way forward. Add one row to TestFlagFarmKeys with an environment marker as the value."
---

The change does what D12 asks.
`gate.farm.enabled` alone decides, every linked peer that runs tier runs for this machine is weighed in name order, the four keys stay in the files unread, and the notice is registered.
No finding blocks.

I ran tier0 of `gateslot`, `configengine`, `configreg`, `gatecli`, `hubview`, `peercli`, `viewcli`, `lymnet/farmcore` and `lymnet/farmserve`: 2817 passed, 71 skipped, none failed.
I ran no integration tier, so the peer service, live farm and hub view integration tests were only read.

Verdicts on the focus entries:

- **Where code can go.** Sound.
  `sendsTo` needs a join, `--send`, a peer that farms for this machine and no block, and the farm server holds its own policy at every lease.
  A machine without `--send` still names its farm-on hubs in its offer, by origin and packages, and sends no code.
  `unnamedHubWayForward` describes that behaviour.
- **Directory move.** A throttle and the paired hubs follow the first gate call, since reading the absent new record creates no directory.
  A renamed machine's directory follows too. One gap, F6.
- **Retired keys.** Each layer that can hold one loads, warns once and names an unset that removes it.
  The local layer refuses them, as it did before. One gap, F4.
- **Reinterpretation.** The board marker makes it one mail per hub; a hub with the farm off or with no `gate.yaml` gets none. One edge, F8.
- **Scope and leftovers.** F1, F3 and F7. The name order holds at each placement site, since all take the order of `ChoosePeer`.
- **Removed test rows.** The remaining rows cover the D12 acceptance line. One removal lacks its trailer, F2.

### [MEDIUM] The creel help names one of the operator's machines

**Location:** internal/creelcli/cli.go:371

**Issue:** The help of `lym creel post` gives `osl-1046::ly:orch` as its example of an orch on another machine.
The record's criterion says no code, message or default names one of the operator's own machines.
The diff replaced the same kind of example in the slack, machine and peer help and in the orch template, and missed this one.

### [MEDIUM] A dropped assertion has no trailer

**Location:** lymnet/peerservice/meeting_integration_test.go:955

**Issue:** The subtest on a peer blocked while linked used a hub that did not name `beta` and asserted that it got no farm connection.
It now uses a hub with no farm token.
The old behaviour is gone with the peer list, but none of the range's six `Loosened-Check:` trailers names this test.

### [LOW] Texts still speak of listed peers

**Location:** internal/dobbyengine/template.yaml:15

**Issue:** The `gate_host` text says `farm` waits for "a connected listed peer alone", and the comment of `GateHostFarm` says the same.
The package doc of `peercli` says a peer "is listed for" a hub.
An operator who reads the template would look for a list that no longer exists.

### [LOW] The reconcile a warning names removes the kept keys

**Location:** internal/configengine/config.go:355

**Issue:** With `guard_tier` and `farm.peers` in one hub file, one warning keeps `farm.peers` until no older build reads the file.
The other names `lym config reconcile --layer default --apply` for `guard_tier`.
That command runs with `PruneUnknown`, and `pruneSparse` then removes every unit the template lacks, `farm.peers` included.

### [LOW] The hub view can credit the wrong farm machine

**Location:** internal/hubview/farm.go:272

**Issue:** A peer that serves as its own user has no farm machine record.
A hub with one such peer and one farm-user peer has one paired row, and the shortcut gives that row whatever farm is connected.
Both peers are now live with no setting, so the mix is ordinary.
Names in both places are machine names now, so a plain comparison is enough.

### [LOW] A directory move fails a run that waits for the throttle slot

**Location:** internal/gatecli/farmmachine.go:398

**Issue:** `holdThrottleSlot` tries a lock at a path under the old directory once each interval.
After another gate call renames that directory the try fails to open the file, and `holdThrottleSlot` returns the error before it asks whether the throttle holds.
It needs a throttle in force and a waiting run at the moment of the one move.

### [LOW] The guide does not say which farms take no throttle

**Location:** docs/gate-farm.md:950

**Issue:** The guide's setup makes a Linux machine serve as the operator's own user.
The throttle section says a throttle covers every tier this machine sends to a farm machine.
`farmThrottle` returns none for an own-user peer, and no record of it exists for the verb to name.
A reader with a Linux desktop as the farm is told that no farm machine is paired.

### [NIT] An environment marker hides the notice

**Location:** internal/gateslot/reinterpret.go:561

**Issue:** The loader expands environment markers, and the reinterpretation decodes the raw file.
A marker fails to decode as a bool, which reads as nothing to flag.

## Rejected

- Neutral machine names in the slack, machine and orch files as unrequested scope (`lens:code-scope`, finding 2): the record's D2 acceptance criterion asks for them.
- `docs/dotnet-hub.md` and the benchmark pages naming the operator's machines: the criterion covers code, messages and defaults, and the pages record measurements.
- Recording names such as `neve-swaps` in the test kits: they name the source of a recording, not a default or a message.
- `lym gate farm throttle` listing a farm under its earlier name until the first gate call: the refusal names the listed names, and the next gate call moves the directory.
- No change in `internal/hubgeom`: the entry's package list is an estimate, and no goal point needs one there.
