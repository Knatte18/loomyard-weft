```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens over the diff. I traced each case through the code and ran nothing.

**List: function or branch, case run, result**

| Function or branch | Case run | Result |
| --- | --- | --- |
| `anchorProvision` | no farm language; first unreadable; second unreadable | correct |
| `anchorProvision` | an extra is readable, but the farm cannot keep it | wrong (finding 1) |
| `rereadAnchorToolchains` | read fails with and without an earlier read | correct |
| `toolchainOf` | no match, gives the zero value | correct |
| `listenerDrainCause` | second language moved; first or second first readable after start; nothing read yet | correct |
| `languageBuildLine`, `farmLanguageBuildLine` | row with no build; two rows of one farm language | correct |
| `farmReads.of`, `worktreeToolchain`, `dependencyCause` | nil map; failed read kept per language | correct |
| `farmDependencies` | own over cap; extra unreadable; unlisted extra over cap | correct |
| `farmDependencies` | listed extra after an unlisted extra that fits | wrong (finding 2) |
| `farmDependencies`, `dependencyCause` | Python tier with its own `dir` | wrong (finding 3) |
| `restoreProjects` | failure kept for its own language only | correct |
| `dependencyToolchain`, `worktreeTree.toolchainReader`, `Dependencies` | own; tier-named extra; config-only extra; nil `toolchains` | correct |
| `leaseRequest`, `leaseRequestBytes` | empty dependencies | correct |
| `keepOffsOf`, `noLocalCandidate`, `localRerunBar`, `failPlacement` | row, `all`, both, none | correct |
| `awaitPeersAhead` | empty or single-run plan; first run needs a peer; kept-off run after a local one; cancel | correct |
| `listenerLeaser.Farm` row refusal | zero `since` counts as past grace, so no wait | correct |
| `farmBar`, `farmPrograms` | row with no farm language; no extras | correct |
| `runTest` listener-start message | no run without a local candidate; mixed plan | correct |
| `TierFarmLanguages`, `FarmLanguages`, `OfferPackages` | `none` beside `go`; toolchain also named by a tier | correct |
| `HubLanguages()[1:]` in `hubfacts.go` | hub of one row | correct, never empty |
| `provisionedFor`, `toolchainRefusal` | no language named; first has no version; language not provisioned; held version | correct |
| `admitLease`, `admitRow` | no row in the request; blocked peer; `all` | correct |
| `admitHub` | own row admitted; only another row admitted | correct |
| `admitHub` | every row refused by separate entries | wrong cause for other rows (finding 4) |
| `queueReport`, `sameAdmission`, `beginProvision` | nil and empty row refusals; one row lifted later | correct |
| `keptOffStays`, `noFarmCause`, `linkedLanguages` | mixed kept-off rows; hub disabled | correct |

**Findings**

1. **MEDIUM, design, `internal/gatecli/farm.go` (`anchorProvision`)**
   - Summary: one tier language whose toolchain the farm cannot keep takes the farm down for every tier of the hub.
   - Every readable tier language now goes out as an extra toolchain. On the farm, `openToolchainStream` fails for a language it does not know or a version its pattern refuses. `beginProvision` then answers the whole Provision down, and `queueLease` refuses every lease.
   - Case today: a Python hub with a Go tier and a development Go build. `go env GOVERSION` does not match `^go[0-9]+…`, so the Python tiers lose the farm too.
   - Case later: a tier of a newly added row, against a farm of an earlier build. The hub's other tiers worked there before that tier was added. If the farm got past the Provision, `runRequest` would still refuse each run for an unknown extra language.
   - Before this diff, only a hand-listed `gate.farm.toolchains` entry could cause this.
   - Evidence: `lymnet/farmserve/connection.go:452-466`, `lymnet/farmserve/provision.go:407-412`, `lymnet/farmserve/runner.go:136-141` and `362-376`, `internal/langtable/languages.yaml:49`.

2. **MEDIUM, design, `internal/gatecli/farmlanguage.go:128-155` (`farmDependencies`)**
   - Summary: dependencies of a language that only another tier names can still keep a run off the farm, depending on order.
   - `FarmLanguages` puts tier languages before those only `gate.farm.toolchains` names. An unlisted extra is measured before the listed ones are added, and it is never dropped again.
   - Case: a Python tier, an unlisted Go extra that nearly fills the frame, then a listed dotnet extra. The total passes the cap, so the function returns `errOverFrameCap` and the run stays home. Without the Go extra it would fit.
   - This contradicts the function's doc and `docs/gate-farm.md` ("those of a language that only another tier names are left out").
   - Fix: add the listed languages first, then the unlisted ones while they fit.

3. **MEDIUM, design, `internal/gatecli/farmlanguage.go:113` and `:218`**
   - Summary: a tier's toolchain and dependencies are read at the worktree root, never in the tier's `dir`.
   - Case: a Go hub whose Python tier has `dir: py`, with `py/uv.lock` and `py/.venv`. `readUVLock` opens only `&lt;root&gt;/uv.lock`, so `dependencyCause` bars the tier and it gets no wheels. `uv python find` also runs at the root, not in `py`.
   - A single-language hub already had this limit. It matters more here because the goal says a Python tier in a hub of another first language gets its wheels, and `docs/python-hub.md:144-151` supports a `.venv` in a tier's `dir`.
   - Evidence: `lymnet/farmcaller/uvlock.go:205-208`, `internal/gatecli/farmlanguage.go:192`.

4. **LOW, design, `lymnet/farmserve/peers.go` (`admitHub`)**
   - Summary: when every row is kept off, the refusal names only the hub's own row, so a run of another row gets the wrong cause and way forward.
   - Case: a hub of `go` and `python`, and a farm that keeps off both as separate entries. `rowRefusals` comes back nil and `Refusal` is the `go` one. `listenerLeaser.Farm` returns that for the Python tier, telling the operator to run `lym peer keep-off --remove go`. After that step the Python tier is still refused.
   - Evidence: the `refusal != ""` return in `admitHub`, and `internal/gatecli/farmleaser.go:127-130`, which reads `Refusal` before `RowRefusals`.

**Tool calls (2)**
- `uvlock.go`, `npmlock.go`, `cargolock.go`, the dependency fields and `tierchecks.go`: my context lacked where a lock file is looked up and what a tier's config must hold.
- `docs/languages.md`, `docs/python-hub.md`, `sendProvision` and the `Provisioned` uses: my context lacked the documented tier `dir` support, and the provision sender had been cut from an earlier output.

I created no throwaway repository.
