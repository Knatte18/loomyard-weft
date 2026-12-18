---
verdict: BLOCKING
findings:
  - id: F25
    severity: BLOCKING
    class: consistency
    location: "_lym/plan/00-overview.md:3"
    summary: "Fix site _lym/plan/09-peer-service-discovers.md:15. Card 9 does not carry the amendment 'The peer service's policy test lives in farmserve_test': it still edits lymnet/farmserve#TestThePeerServiceWritesThePolicyOnceItsDirectoryExists, which does not exist"
    fix: "Edit `_lym/plan/09-peer-service-discovers.md`, not the overview. In card 9's **Edit:** list replace `lymnet/farmserve#TestThePeerServiceWritesThePolicyOnceItsDirectoryExists` with `lymnet/farmserve_test#TestThePeerServiceWritesThePolicyOnceItsDirectoryExists`. The card's Intent sentence about the test stays as it is."
  - id: F26
    severity: BLOCKING
    class: scope
    location: "_lym/plan/00-overview.md:3"
    summary: "Fix site _lym/plan/09-peer-service-discovers.md:39. Card 9 does not carry the amendment 'InWSL also reads the kernel release': InWSL checks only WSL_DISTRO_NAME and the WSLInterop file, so the peer service on a distribution with interop off reads as off WSL"
    fix: "Edit `_lym/plan/09-peer-service-discovers.md`, not the overview. In card 9's Intent replace the InWSL sentence with: `InWSL` reports a WSL distribution as `peercli`'s `wslDistro` does, without the name the module does not need: by `WSL_DISTRO_NAME`, by the `WSLInterop` file, or by `/proc/sys/kernel/osrelease` naming `microsoft` in any case. `lymnet` imports no lym package, so `peerservice` declares the release path and the mark itself and takes neither from `internal/desktoplauncher`."
  - id: F27
    severity: BLOCKING
    class: consistency
    location: "_lym/plan/12-peer-join.md:44"
    summary: "Card 12 does not carry the amendment 'peer join reads lacking root steps through peercli's helper': runJoin calls LackingRootSteps with d.wsl, and Uses omits internal/peercli#lackingRootSteps"
    fix: "In card 12 add `internal/peercli#lackingRootSteps` to **Uses:**, and in the Intent replace `the lacking root steps (`LackingRootSteps`, with `d.wsl`)` with `the lacking root steps through `lackingRootSteps` with `farmUserPending` false, which hands `peerengine.LackingRootSteps` the distribution name `d.wsl` returns`."
  - id: F28
    severity: BLOCKING
    class: scope
    location: "_lym/plan/00-overview.md:3"
    summary: "Fix site _lym/plan/06-package-lines-name-peer-start.md:7. Card 6 does not carry the amendment 'The lacking-package lines' command lives in farmInstallCommand': it neither edits nor names internal/gatecli#farmInstallCommand, which writes the command runFarmPair and farmLackingWarning print"
    fix: "Edit `_lym/plan/06-package-lines-name-peer-start.md`, not the overview. In card 6 add `internal/gatecli#farmInstallCommand` to **Edit:**, and in the Intent say that the reworded way forward replaces the `sudo apt-get install` command that function returns, which `runFarmPair`'s lacking line and `farmLackingWarning` both call. What the reworded text says for a package outside `gate.farm.packages` is finding F29's."
  - id: F29
    severity: BLOCKING
    class: decision
    location: "_lym/plan/00-overview.md:3"
    summary: "Fix site _lym/plan/06-package-lines-name-peer-start.md:23. Card 6 sends every lacking package to the peer setup script, but that script never gets the toolchain library packages (libunwind8 and libicu-dev for dotnet, gcc and libc6-dev for rust) that the lacking lines also name, since an offer carries gate.farm.packages alone"
    fix: "The fix lands in `_lym/plan/06-package-lines-name-peer-start.md` and, under choice (b), in cards 2, 7 and 11, not in the overview. The parent decides, recorded with `lym loom decision add`, between two choices; the target needs the record because each departs from a settled text. (a) Keep the direct command for packages the approval does not carry: the reworded way forward names `lym peer start` and the printed peer setup script for packages in `gate.farm.packages`, and keeps `sudo apt-get install --no-install-recommends <packages>` in the farm machine's distribution for any other, such as a toolchain's library. The line may state both routes, so `farmInstallCommand` and `farmLackingWarning` need not tell the two kinds apart. This amends the ahead-align entry 'The lacking-package lines' command lives in farmInstallCommand', which says the new wording replaces the command; card 6 then also keeps the apt-get sentence in the comments that speak of toolchain libraries. (b) Carry the libraries in the offer: each hub's packages are `gate.farm.packages` plus the `SystemPackages` of the hub's farm language and of `gate.farm.toolchains`' languages, filled by card 2's `liveHubs` and card 7's `hubFactsReader` through `Config.Languages.FarmOf`, with card 11 showing them on the yes. This changes D3, which names the hub's `gate.farm.packages`."
  - id: F30
    severity: BLOCKING
    class: consistency
    location: "_lym/plan/12-peer-join.md:52"
    summary: "Card 12 has peer join print the literal agent address <machine>::ly:orch: it forms an agent name outside internal/agentname (PATTERN-agent-addressing), and ly is this repository's shortname, not the peer hub's"
    fix: "In card 12's Intent replace `lym creel post <machine>::ly:orch \"<text>\"` with `lym creel post <machine>::<shortname>:orch \"<text>\"`, where `<machine>` is the peer's name and `<shortname>` stays a placeholder for the hub on that machine, composed with `agentname.FormatMachineAddress(peer, \"<shortname>:\"+agentname.RoleOrch)` with no literal shortname. Add `internal/agentname#FormatMachineAddress` and `internal/agentname#RoleOrch` to **Uses:**."
---

The only hunk changed in a listed file since round 3 is `approved: true` in `00-overview.md`, which raises no defect of its own.
Every finding here sits on a card that an amending entry names: cards 6, 9 and 12.
The previous round listed no findings, so there is no `prior` list.

F25, F26, F28 and F29 are located at that changed line, though their fix sites are the card files each one names.
The round check refuses those card files: it matches a card named by an amending entry by its zero-padded file stem or its bare slug,
and the entries write cards 6 and 9 as `6-…` and `9-…`, so neither matches (`namedByAmendment` in `internal/burlerengine/roundcheck.go`).
Card 12 matches, so F27 and F30 keep their own path.
The mismatch affects cards 1 to 9 in any run and is for the parent to file.

The F25, F27, F28 and F30 target changes, overlaid together with `lym loom validate-plan --overlay`, report no blocking finding.
The baseline overlay reports one, `glyph-not-found` on the card 9 ref of F25.

### [BLOCKING] Card 9 edits a test ref that does not exist

**Location:** `_lym/plan/00-overview.md:3`, fix site `_lym/plan/09-peer-service-discovers.md:15`

**Issue:** The landed test is in `lymnet/farmserve/peerservice_test.go`, package `farmserve_test`.
The card still names the `farmserve` ref, against the ahead-align entry that replaces it, and the plan gate refuses it.

### [BLOCKING] Card 9's InWSL misses the kernel-release check

**Location:** `_lym/plan/00-overview.md:3`, fix site `_lym/plan/09-peer-service-discovers.md:39`

**Issue:** `wslDistro` in `internal/peercli/start.go` also reads the kernel release.
The peer service runs under a systemd user unit that sets no `WSL_DISTRO_NAME`,
so with interop off the card's two checks both miss, and the service listens on no address.

### [BLOCKING] Card 12 does not read lacking root steps through the helper

**Location:** `_lym/plan/12-peer-join.md:44`

**Issue:** The ahead-align entry names `lackingRootSteps` in `internal/peercli/start.go` and adds it to the card's Uses.
The card has neither.

### [BLOCKING] Card 6 omits farmInstallCommand

**Location:** `_lym/plan/00-overview.md:3`, fix site `_lym/plan/06-package-lines-name-peer-start.md:7`

**Issue:** `farmInstallCommand` in `internal/gatecli/farmlacking.go` is the one place that writes the apt-get command both gatecli lines print.
The card's grep matches it, but its list of lines and its targets leave it out.

### [BLOCKING] The new wording promises installs the approval never carries

**Location:** `_lym/plan/00-overview.md:3`, fix site `_lym/plan/06-package-lines-name-peer-start.md:23`

**Issue:** The card's premise is that card 5 carries the lacking packages into the peer setup script.
`farmSetupPackages` in `internal/gatecli/farmssh.go` builds the pairing's list from the tool packages, `gate.farm.packages`,
and the `SystemPackages` of the hub's farm language and toolchains; `pair.go` prints what the farm lacks of that list.
`provisionPackages` in `lymnet/farmserve/provision.go` adds the same libraries to the farm server's lacking warning.
The offer's hubs carry `gate.farm.packages` alone (cards 2 and 7, D3),
and the peer setup script installs its base packages plus the approved ones.
On a dotnet hub the operator would follow the new line, run the script and approve again,
and `libicu-dev` would still be missing, with the one working command gone from the message.

### [BLOCKING] Card 12 hard-codes this repository's orch address

**Location:** `_lym/plan/12-peer-join.md:52`

**Issue:** An orch's name is `<shortname>:orch`, and the shortname is the hub's own.
`peer join` runs on any hub and speaks of another machine's hub, so `ly:orch` reaches no orch unless that hub is `ly`.
The background of `PATTERN-agent-addressing` gives the forming of agent names to `internal/agentname` alone.

## Rejected

These defects were found in the full read and are not admitted, since this round is incremental:
each is below `BLOCKING`, on a card no amending entry names, or both.
They are listed for the parent.

- MEDIUM, card 12: `rootStepsNote` prints the command of the script the last `lym peer start` wrote, without `startWayForward`.
  `Approve` rewrites no script, so after an approval adds a package the printed command does not install it.
- MEDIUM, card 10: `peer-service.json` holds one meeting per machine name with no cap.
  Card 8 bounds the pending store and the credential directory against many hello names, and this third store has no such bound.
- MEDIUM, cards 7 and 8: card 8's meeting rows need the named fact sets to share origins with differing packages and peers naming both machines.
  Card 7 states neither, and card 8 does not target `netkit`.
- LOW, card 10: the per-link wait is not added to the `PATTERN-daemon-wakeups` background.
  Its file is not named either, so it may miss `unboundedWaitFiles`.
- LOW, card 8: `Discovery` has no seam for `SSHDAnswers`, so whether a non-farm-user offer in the meeting test names a user depends on the test host's sshd.
- LOW, cards 6 and 11: the pending form `lym peer approve <hub machine>` that card 6 words resets an approved peer's slot cap to the default 1,
  since `Approve` sets `max(approval.Slots, 1)`.
- LOW, card 7: the new file `cmd/lym/hubfacts_integration_test.go` is not a **Create:** target.
- LOW, card 7: `pattern/PATTERN-test-stand-ins.md` sits under **Extends:**, but the card rewrites its sentence on the hub facts reader's stand-in.
- LOW, card 10: it widens the tier0 `TestDecodePairing` and states no seconds estimate.
- NIT, overview: the headroom decision's `PATTERN.md` size predates the dependency merge.
  The file is now past the headroom line before card 13, and card 13's net change still shrinks it.
