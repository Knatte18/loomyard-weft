---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    location: docs/research/ts-farm-node-toolchain.md:60
    summary: "The Aim's item to confirm the node-dist toolchain is sent is not shown done: the farm already held v22.24.0, and the report lists the send under Not exercised without saying whether a run that forces it was weighed within the trial bounds."
    fix: "Leave the report's wording in place and defer to the run's parent, who picks one of two choices. Either accept the gap as the report states it at docs/research/ts-farm-node-toolchain.md:15 and :60. Or authorise one more farm tier run (one of the three allowed has been used) with a Node version the farm does not hold, such as a second fnm-installed version on the PATH of the hub's gate calls, or with v22.24.0 removed from the farm's toolchain store. Installing another Node or touching the farm machine is outside the lym verbs the trial bounds allow the writer, so the writer cannot take it without that ruling. If that run is made, the report gains a line quoting the listener's `farmlisten: sending a farm this machine's toolchain distribution` log line (internal/farmlisten/provision.go:167) and the bullet at line 60 is dropped."
  - id: F2
    severity: LOW
    class: consistency
    location: docs/research/README.md:288
    summary: "The new study is listed under `## languages — hubs of a language`, while the index puts every farm trial of a language hub, pyt-septim-farm-trial, farm-dotnet-live-trial and farm-csharp-offline-proof among them, under `## gate — where gate runs execute`."
    fix: "Move the two lines of the `[ts-farm-node-toolchain](ts-farm-node-toolchain.md)` entry (README.md:288-289, the entry line and its `Outcome: open; nothing has yet acted on the study.` line) from the `## languages` list to the end of the `## gate — where gate runs execute` list, right after the `[pyt-septim-farm-trial](pyt-septim-farm-trial.md)` entry and its outcome line. Leave the `typescript-hub-trial` entry and its outcome under `## languages`."
  - id: F3
    severity: NIT
    class: consistency
    location: docs/research/ts-farm-node-toolchain.md:19
    summary: The report writes the farm machine as lowercase septim in prose, where the research directory names it Septim, as pyt-septim-farm-trial.md and the index do.
    fix: "In docs/research/ts-farm-node-toolchain.md:19 change `the farm machine is septim` to `the farm machine is Septim`. Leave the quoted gate output `farm:septim` in the table at line 35 as it is."
---

The diff is one docs commit, `143dc8bbe`, adding `docs/research/ts-farm-node-toolchain.md`,
listing it in `docs/research/README.md`, and recording an outcome for the earlier study's `ts-farm-node-toolchain` finding.

### [MEDIUM] The send of the node-dist toolchain is not confirmed

**Location:** docs/research/ts-farm-node-toolchain.md:60

**Issue:** The Aim asks to pair the hub, confirm the node-dist toolchain is sent, and run one tier.
Pairing and the tier run are shown done.
The send is not: the listener's state record lists `typescript` `v22.24.0` as held by the farm, which comes from the farm's Hello,
and `provision` sends a distribution only for a toolchain the Hello does not list (`sendsToolchain`, internal/farmlisten/provision.go:127).
The report says so honestly, so this is no wording defect.
What is left open is the parent's call: whether the trial stands without the send, or whether one more run, which the writer could not start within the trial bounds, should force it.

### [LOW] The new study sits under the languages heading, apart from the other farm trials

**Location:** docs/research/README.md:288

**Issue:** The index groups studies by topic.
A Python hub's farm trial and both .NET hub farm trials sit under `gate — where gate runs execute`.
This study is a TypeScript hub's tier on the farm, the same kind of study, but it was added under `languages`.

### [NIT] Septim's name is lowercase in the report's prose

**Location:** docs/research/ts-farm-node-toolchain.md:19

**Issue:** The rest of the research directory capitalises the machine names; this report capitalises Neve and not Septim in the same sentence.

## Rejected

- The claims about how lym behaves hold against the code.
  A farm keeps a sent distribution only through `storeToolchain` and runs a tier's toolchain from `toolchainDir` (internal/farmserve/provision.go, runner.go:343), so "only from its own toolchain store, which a caller's stream fills" holds.
  A send logs `farmlisten: sending a farm this machine's toolchain distribution` at Info (internal/farmlisten/provision.go:167), so a missing line means nothing was sent, and `Held` is rewritten from the farm's Hello (internal/farmlisten/state.go:75), so the farm held the version before this hub connected.
  `nodeDistRoot` refuses a root of `/usr` or `/usr/local` (internal/farmlisten/node.go), and an fnm path such as `.../node-versions/v22.24.0/installation/bin/node` passes it.
  `lym gate farm pair` writes `gate.farm.listen` (internal/gatecli/pair.go:93; docs/gate-farm.md, "The caller's inbound port").
  The inference "had been sent earlier" is worded no stronger than the seen record, and the report states that no searched log names the sender.
- The first `--host farm` call running nothing is no gap in lym: a pass of the same tree is carried by design, and `--no-carry` treats every tier as `carry: false` (internal/gatecli/doc.go:47).
  The report states the reuse and the call that sent the run.
- The new outcome clause for `typescript-hub-trial` names `ts-farm-node-toolchain`, which matches the finding at docs/research/typescript-hub-trial.md:85.
  The preamble and the index line carry the same item, the clause gives the run's slug as the directory's outcome rule asks, and `status: acted-on` is unchanged and still true.
- The new report's preamble has the five fields and `status: open`, and its index line opens with `open`, as PATTERN-research-preamble requires.
- `_lym/landing/summary.md` matches the diff, and its `two-way` door and `docs` blast radius fit a diff that changes three docs and no format, setting or data.
