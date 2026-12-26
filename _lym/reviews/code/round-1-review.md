---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farm.go#anchorProvision
    summary: "One tier language whose toolchain the farm cannot keep, by its version's form or as a row the farm's build lacks, takes the farm down for every tier of the hub"
    fix: "Two parts. (1) Version form: add one helper in internal/gatecli/farm.go that calls farmcaller.CallerToolchain and then returns an error when languages.Of(string(language)) gives facts whose VersionPattern (exported field of farmlang.Facts) does not match the version. Call it from both anchorProvision and rereadAnchorToolchains, so an unkeepable version counts as unread in both. If only anchorProvision used it, the reread would drain the listener for a toolchain it can never provision. (2) Unknown language: add an optional field to farmwire.Hello (lymnet/farmwire/messages.go), such as `languages,omitempty`, naming the languages the farm serves, filled in farmserve from servedLanguages(). In sendProvision (lymnet/farmcaller/provision.go) leave out each extra toolchain whose language a non-empty list lacks, and clear SendsToolchain for the first one the same way. In serveClient (lymnet/farmlisten/socket.go) leave the same languages out of the run's ExtraToolchains, since runRequest in lymnet/farmserve/runner.go refuses a run for one unknown extra. Listing the languages needs the Hello kept on the held link; where the listener stores it is unverified beyond record.Held. Add the key to the Hello row of TestDecodePairing. A farm that sends no list is sent everything as now, which is safe while no row is newer than its build."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/farmlanguage.go:128
    summary: "Dependencies of a language only another tier names can still push a run over the frame cap and keep it off the farm, when a gate.farm.toolchains language follows it"
    fix: "In farmDependencies, add the languages listed in e.cfg.Farm.Toolchains before the unlisted ones, then add each unlisted language only while the request stays within farmwire.MaxFrameBytes. Two passes over e.cfg.FarmLanguages() do it: the first takes the listed languages with no cap check, the second the others with the present check. The final size check then fails only on the run's own and the listed dependencies, as the function's doc and docs/gate-farm.md say."
  - id: F3
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/gatecli/farmattempt.go:603
    summary: "A slow fetch of another tier's dependencies ends the whole farm attempt, so one language's packages can keep another language's tier off the farm"
    fix: "In the loop over extraGroups in runFarmAttempt, treat an end by the dependency bound like any other failed gathering of another language: log the existing warning and go on without that group, instead of returning tierResult{fallback: ...}. Keep the fallback for the run's own dependencies above the loop, and keep returning when ctx itself has ended. Update the function's doc sentence on the bound to say it covers the run's own dependencies. Rewrite the row `a dependency gathering of another language that stalls past its bound falls back with no record` in internal/gatecli/farmattempt_test.go to expect the run to go ahead without that language's dependencies, and name the changed assertion and its cause in a Loosened-Check trailer. That the rewritten row still fails when the code is broken is unverified."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-affected-set
    location: internal/gatecli/farm.go#farmStatusOf
    summary: "`lym gate status` shows a farm that refuses one of the hub's rows as up with no reason, though it showed the cause when the hub's own row was kept off before"
    fix: "In farmStatusOf add a key such as row_refusals holding record.Queue.RowRefusals when it is not empty, and the same key on each entry of others from that link's Queue. Leave up as it is, since the farm takes the other rows. Name the key in the function's doc comment. In failPlacement (internal/gatecli/farmchoice.go) let the way forward say that `lym gate status` must show a linked peer that takes runs of the tier's row."
  - id: F5
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/gatecli/farmroute_test.go#checkFarmRunsBeside
    summary: "The test over every table row never reaches the choice of a tier's dependencies, which only hand-named go, dotnet and python rows cover"
    fix: "Extend checkFarmRunsBeside, with no new test function. Give each language's settled read a toolchain with that language and a non-empty version. For each tier whose row has a farm language, check for every language of cfg.TierFarmLanguages() that exe.dependencyToolchain(own, language)() returns that settled toolchain, or the settled error for the broken language. A row whose dependency kind reads the toolchain is then covered with no edit."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: lymnet/farmserve/peers.go#admitHub
    summary: "When a farm keeps off every row of a hub by separate entries, a run of the second row is told the first row's cause and way forward"
    fix: "In admitHub, record a row's refusal in rowRefusals when its verdict is farmcore.AdmitRowKeptOff, and return the map also when no row is admitted. In listenerLeaser.Farm (internal/gatecli/farmleaser.go) put the RowRefusals case ahead of the Refusal case, so a run gets its own row's cause. Update the doc comments of admitHub, queueReport and farmwire.QueueReport.RowRefusals, which now say the map is set only while another row is admitted."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/peercli/cli.go:558
    summary: "The help of `lym peer keep-off` still says a server refuses the leases of a whole hub of a kept-off row"
    fix: "In the Long text of the keep-off command, say that a server refuses a lease for a tier of a kept-off row and takes the hub's other tiers, and that a hub whose caller runs an earlier lym is judged by its gate.scoper alone. Change `never moves a hub's runs` to speak of the hub's runs of that row."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/doc.go:336
    summary: "The package doc says every tier run under the python scoper stays on this machine, which contradicts the farm section this diff edits in the same file"
    fix: "Delete the line `The scoper names no farm language, so every tier run stays on this machine.` from the python scoper's paragraph of internal/gatecli/doc.go. The python row of internal/langtable/languages.yaml owns a farm block."
  - id: F9
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: lymnet/farmcore/peers.go:145
    summary: "The comments of AdmitFacts.Row, AdmitRowUnnamed, AdmitRowKeptOff and Admit still describe the row as the pairing's, though it is now the judged run's"
    fix: "In lymnet/farmcore/peers.go describe AdmitFacts.Row as the language row being judged, empty when none is named, and reword the comments of AdmitRowUnnamed, AdmitRowKeptOff and Admit from the pairing's row to that row."
  - id: F10
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/gatecli/tierrun.go:82
    summary: "Two field comments describe the old per-hub language: farmExtraToolchains and OfferHub.Packages"
    fix: "In internal/gatecli/tierrun.go say farmExtraToolchains are the toolchains of languages besides the run's own. In lymnet/peerengine/offer.go line 83 say Packages are the hub's configured farm packages and the system packages of each language its farm runs need."
---

The diff makes the change the goal asks for.
A run's language, toolchain, dependencies, lease and kept-off check all follow the row of its tier.
The code that chooses between languages names none of them.
No finding blocks.
This review read the code and ran no test or farm run.

### [MEDIUM] One unkeepable toolchain takes the farm down for the whole hub

**Location:** internal/gatecli/farm.go#anchorProvision

**Issue:** Every readable toolchain of a tier's language now goes out with the Provision.
On the farm, `openToolchainStream` (`lymnet/farmserve/provision.go`) fails for a language it does not run or a version its pattern refuses.
`beginProvision` then answers the whole Provision down, and `queueLease` refuses every lease of the hub.
A Python hub with a Go tier and a development build of Go loses the farm for its Python tiers too.
A tier of a language row added later does the same to the hub's other tiers on a farm of an earlier build.
Before the diff only a hand-listed `gate.farm.toolchains` entry, or the hub's own language, could do this.
The goal asks that one language's toolchain hold back only its own tiers, for later rows and earlier builds too.

### [MEDIUM] The frame-cap rule depends on the order of the languages

**Location:** internal/gatecli/farmlanguage.go:128

**Issue:** `FarmLanguages` lists the tiers' languages before those only `gate.farm.toolchains` names.
An unlisted language that fits on its own is kept, and a listed one after it is added with no check.
The final check then returns `errOverFrameCap`, and the run stays on this machine.
Without the unlisted language the request would fit, and before the diff that run went to the farm.
`docs/gate-farm.md` says the unlisted dependencies are the ones left out.

### [MEDIUM] A slow fetch for another tier ends the run's farm attempt

**Location:** internal/gatecli/farmattempt.go:603

**Issue:** All groups share one bound of ten minutes (`defaultFarmDependencies`).
When another language's group runs into it, the attempt returns a fallback, while any other failure of that group is only a warning.
The diff now sends the dependencies of every tier's language with every run.
So a Go tier of a hub with large Python wheels can lose its farm attempt to them.
A run with no local candidate can then fail for them.
An existing test row pins this fallback, but from a time when only hand-listed languages reached it.

### [MEDIUM] `lym gate status` hides a row refusal

**Location:** internal/gatecli/farm.go#farmStatusOf

**Issue:** A farm that keeps off one row of a hub sends an empty `Refusal` and a filled `RowRefusals`.
`farmStatusOf` and `State.DownReason` read `Refusal` alone, so the status is `up: true` with no reason.
A failed run of that row tells the reader to wait until `lym gate status` shows a peer that takes runs, which it already does.

### [MEDIUM] The per-row proof stops short of the dependencies

**Location:** internal/gatecli/farmroute_test.go#checkFarmRunsBeside

**Issue:** The operator's decision asks for a test over every row of the table, so that a new row is covered with no edit.
The helper marks each language's dependency check as done and builds its request with no dependencies.
Which toolchain picks a language's dependencies is therefore tested only by the hand-named rows of `TestFarmDependencies`.
The per-row tests do cover the bar, the kept-off rule, the request's language and row, and the offered languages and packages.

### [LOW] The second row's run gets the first row's refusal

**Location:** lymnet/farmserve/peers.go#admitHub

**Issue:** With `go` and `python` both kept off by their own entries, `admitHub` returns the `go` refusal and no row refusals.
The leaser gives a Python run that cause, with `lym peer keep-off --remove go` as the way forward.
The Python tier is still refused after that step.

### [LOW] The `keep-off` help describes the old rule

**Location:** internal/peercli/cli.go:558

**Issue:** It says a server refuses leases of a hub of a kept-off row.
The server now refuses the leases of that row's tiers and takes the hub's others.

### [LOW] The package doc says Python tiers never leave this machine

**Location:** internal/gatecli/doc.go:336

**Issue:** The sentence was wrong before the diff too.
The diff edits the farm section of the same file to say that tiers go in their own language, and leaves this line contradicting it.

### [LOW] The admission rule's comments speak of the pairing's row

**Location:** lymnet/farmcore/peers.go:145

**Issue:** `admitRow` now passes the row a lease names, or any row of the hub.

### [NIT] Two field comments name the hub's language

**Location:** internal/gatecli/tierrun.go:82

**Issue:** For a Python tier of a Go hub, `farmExtraToolchains` holds Go.
`OfferHub.Packages` in `lymnet/peerengine/offer.go` now also covers every language the tiers name.

## Rejected

- Lock files and toolchains are read at the worktree root, never in a tier's `dir` (lens code-correctness, finding 3): true, but `docs/python-hub.md` states the root `uv.lock` as the rule, the limit is the same in a hub of one language, and it holds back only that tier.
- `internal/machinesetup/report.go` reads only `gate.scoper` and `gate.farm.toolchains`: the study's list gives machine setup to its task 6, not to this task.
- A farm of an earlier build judges a new caller by the hub's own row: the pair keeps working, which is what the goal asks, and `docs/gate-farm.md` states the limit.
- `awaitPeersAhead` skips later runs when the plan's first run needs a peer: the function's doc states this, and each later run still waits or fails at its own start.
