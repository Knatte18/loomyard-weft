```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I checked what the diff's changes force outside the lines it touches.

**Affected set, per change**

| Change | Members found | Covered? |
|---|---|---|
| `farmLanguage(cfg, tier)`, `farmPrograms(cfg, tier, …)`, `languageBuildLine` | `farmroute.go`, `farmskips.go`, `farmlanguage.go`, `farm.go` and their tests | Yes. No old-signature caller is left. |
| Meaning of the run's extra toolchains | `farmskips.go`, `docs/gate-farm.md` | Yes, except the field comment in `tierrun.go:82` (F5) |
| Python tiers go to the farm in their tier's language | `docs/python-hub.md`, `docs/gate-farm.md`, `docs/languages.md`, `docs/overview.md`, `farmdoc.go` | Yes, except the package doc `doc.go:336` (F2) |
| Kept-off check per tier (`keepOffsOf`, `noLocalCandidate(run)`) | All callers in `farmchoice.go`, `farmroute.go`, `farmfault.go`, `run.go` | Yes |
| Farm admits a lease per row (`admitLease`, `admitHub`, `admitRow`) | `connection.go`, `farmserve/doc.go`, `keptOffEnded`, `docs/gate-farm.md` | Code yes. The `keep-off` help (F1) and `farmcore/peers.go` comments (F4) no. |
| `QueueReport.RowRefusals` | Written in `peers.go`. Read in `farmleaser.go`. Status readers are `farmStatusOf`, `State.DownReason` and the status bar. | Leaser yes, status readers no (F3) |
| `Pairing.OtherRows`, `LeaseRequest.Row` | `hubfacts.go`, `cmd/lym/hubfacts.go`, `pairing_test.go`, the integration tests | Yes |
| `Provision` extras, `listenerDrainCause` with lists | `farm.go`, `farm_test.go`, `farmcaller/doc.go`, `farmlisten/doc.go`. `farmcore.DrainFacts` still takes one pair, and the caller picks the differing one. | Yes |
| `OfferPackages`, `FarmLanguages` | `cmd/lym/hubfacts.go`, `peercli/link.go`, `gateslot/doc.go`, `docs/gate-farm.md` | Yes, except the comment at `peerengine/offer.go:83` (F5) |
| `lym peer list` lines for kept-off rows | `cli_test.go`, `peercli/doc.go`, the `list` help text | Doc and test yes. The help says nothing false. |
| `gate.farm.toolchains` now only for languages no tier names | `template.yaml`, `keynames.go`, `config.go`, the hub guides. `machinesetup/report.go:228` and `machinecli/setup.go:81` still read only the scoper and this key. | Not a finding: machine setup is task 6 of the study's list (`docs/research/hub-several-languages.md`), not this task. |
| Rule documents | `pattern/PATTERN-language-table.md` updated. The `PATTERN.md` entry line is still true. No PATTERN change was declared to me. | Yes |
| Commit messages | Four commits, no departure trailers. I found none that is needed. | Yes |
| Stencils | None changed. My search of `contracts/` found none describing the farm's language or kept-off rows. | Yes |

**Findings**

- **F1. LOW, consistency, `internal/peercli/cli.go:558`.** The `lym peer keep-off` help is stale.
  - It says "A server refuses leases of a hub of a kept-off row". The server now refuses only the leases of that row's tiers and serves the hub's other rows.
  - It also says keep-off "never moves a hub's runs off this machine when…", which is now per row.
  - Fix: say that the server refuses a lease for a tier of a kept-off row, and that a caller of an earlier build is judged by its hub's own row.
  - Evidence: `internal/peercli/cli.go:556-563`; `lymnet/farmserve/peers.go:118-123`.

- **F2. LOW, consistency, `internal/gatecli/doc.go:336`.** The package doc contradicts the new behaviour.
  - Under the `python` scoper it says "The scoper names no farm language, so every tier run stays on this machine." The python row owns a farm block, and this diff sends Python tiers to the farm with their wheels.
  - The sentence was already wrong at the base. The diff edits the farm section of the same file and leaves this line contradicting it.
  - Fix: delete the sentence.
  - Evidence: `internal/gatecli/doc.go:336`; `internal/langtable/languages.yaml:191-208`; `docs/python-hub.md:224-226`.

- **F3. MEDIUM, design, `internal/gatecli/farm.go`, `farmStatusOf` (the unchanged reader of the changed queue report).** `lym gate status` never shows a row refusal.
  - When a farm keeps off one of a hub's rows, the report's `Refusal` is empty and only `RowRefusals` is set. `State.DownReason` and `farmStatusOf` read only `Refusal`, so status says `up: true` with no reason.
  - Before the change, a farm that kept off the hub's row showed as down, with the cause and the way forward.
  - A run that fails for that row is told to "wait until `lym gate status` shows that a linked peer takes runs". Status already shows that, so this part of the advice misleads. The failure line itself does still carry the peer's own cause.
  - Fix: add the refused rows with their causes to the farm object, for the first peer and for `others`, and name them in the doc comment.
  - Evidence: `lymnet/farmserve/peers.go:211-228`; `lymnet/farmlisten/state.go:174-176`; `internal/gatecli/farm.go`, `farmStatusOf`; `internal/gatecli/farmchoice.go`, `failPlacement`.

- **F4. LOW, consistency, `lymnet/farmcore/peers.go:145`.** The admission rule's comments still describe a per-hub row.
  - `AdmitFacts.Row` reads "the language row the pairing names, the hub's gate.scoper". `AdmitRowKeptOff` and `Admit` speak of "the pairing's row". `admitRow` now passes the lease's row, or any of the hub's rows.
  - Fix: describe it as the row being judged, empty when neither the request nor the pairing names one.
  - Evidence: `lymnet/farmcore/peers.go:145-146,163,172-173`; `lymnet/farmserve/peers.go:151-168`.

- **F5. NIT, consistency, `internal/gatecli/tierrun.go:82`.** Two field comments are stale.
  - `farmExtraToolchains` is described as "languages besides the hub's". It now holds languages besides the run's own, so for a Python tier of a Go hub it holds Go.
  - `lymnet/peerengine/offer.go:83` says an offer's packages are those of the hub's "farm toolchains". They now also come from every language its tiers name.
  - Evidence: those two lines; `internal/gateslot/farmfacts.go:46-63`.

**Tool calls (6; no throwaway repository created)**
1. Searched for every description of kept-off rows. The manifest had only the code that decides them.
2. Searched for uses of the changed names, messages and phrases outside the files already read.
3. Searched the hub guides' farm and toolchain wording, and read the offer and wire docs. Only their diff hunks were in context.
4. Read the `keep-off` and `list` help, the unchanged guide sections, the `farmcore` admission facts and the study's task list. The searches pointed there.
5. Read the machine-setup doc, `DrainFacts`, and searched for assertions of the changed peer-list messages. None was in context.
6. Read the per-scoper section of the `gatecli` package doc, to judge line 336 in place.
