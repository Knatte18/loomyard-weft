```yaml
lens: interactions
outcome: reported
```

Task: interactions lens over decision-record.md (round 2). I checked each pair of decisions that act on the same state.

**Pairs checked**
- D4 ahead-creation (`createGoCachesAhead`) × D4 link refusal in the resolution: **broken**. The host-side creation runs before the refusal and follows a planted link (F-A).
- D4 link refusal × D4 Bound ("one that resolves to a directory takes the tool's writes there"): **broken**. The two read against each other (F-A).
- D13 refusal site (resolution) × D10's halt mechanism (`RefusalOperatorApproval` mark kept in `refusedStart`): **broken** (F-B).
- D2 Bound way forward × D5 `env.keep` × D1 fixture equality: **broken** (F-C).
- Added-after-Discussion entries (F11/Q13, F12/Q12) × Open risks and the ledger: **broken** (F-D).
- D4 and D13 criteria × D4 and D13 Decisions (check start or resolution): **broken** (F-E).
- D4 × D5 (only `{agent_cache}` values created, host paths set only when they exist): held.
- D4 × D13 (new placeholder; an old copy is refused): held, apart from F-B.
- D4 Codex root × `createGoCachesAhead` on launch, open and relaunch: held. open.go:207 and relaunch.go:66 run it before the engine's Prepare or OpenLaunch.
- D4 × D2 (nested lym fills and creates the cache inside the outer tent at the same path): held.
- D5 × D2 (`env.keep` passes the tent settings; the nested lym sets them again): held.
- D6 × D2 (the nested code-run `PATH` comes from an already-resolved session `PATH`): held.
- D6 npmrc probe × D10 and D13 (a refusal for every hub): held; D6's Bound states it.
- D9 × D13 (a budget raise goes through the hub copy and an approval on each machine): held.
- D9 × D4 (a cold restore happens once per hub): held.
- D10 × D13 (a copy without `required: true` passes): held; D10's Bound states it.
- D10 × D2 (a nested start counts `namespaces` and `proc` as provided): held.
- D11 × D2 and D4 (the nested TMPDIR lies in the sized private `/tmp`; caches are on disk): held.
- D7 `except` × private places (`/etc` is no private place): held.
- D8 × D5 C# (NuGet.Config lies under `DOTNET_CLI_HOME` in the cache, not the git config): held.
- D3 × D5 Go (`GOPROXY` `file://` on the default path): held.
- D3 × D6 (resolving `PATH` links is no tool query): held.
- Constraints on `env.set` placeholders and hubgeom `~/` expansion × D5 tent block: held.
- D12 criterion × D2: held.

**Findings**

- **F-A**
  - Severity: MEDIUM. Class: design.
  - Location: `_lym/discussion/decision-record.md:78-81` and `:93-94` (D4).
  - Summary: D4 has two mechanisms over the same subdirectories, and they conflict.
    - `createGoCachesAhead` creates the `{agent_cache}` values on the host before Prepare. A failure there is only logged, and `os.MkdirAll` follows links.
    - The refusal of "a start whose value is a link" sits later, in the start's resolution.
    - So a subdirectory a session replaced with a link to a directory has lym create directories at the link's target, on the host, outside every tent, before any refusal runs.
    - The Bound says such a link "takes the tool's writes there, where the tent's grants still bound them". That contradicts a refusal of link values and leaves out lym's own unconfined creation.
  - Fix: state whether the link refusal covers each created `{agent_cache}` value. State that both creation sites refuse or skip a link before they create beneath it (`Lstat` per component, no following). Bring the Bound into line.
  - Evidence: `internal/shuttleengine/tenter.go:652-666` (logs only; runs ahead of Prepare); `internal/tenting/grantssections.go:113-121` (`os.MkdirAll`); `internal/shuttleengine/open.go:207`, `internal/shuttleengine/relaunch.go:66`.

- **F-B**
  - Severity: MEDIUM. Class: design.
  - Location: `_lym/discussion/decision-record.md:207-211` (D13), together with D10 at `:177-179`.
  - Summary: the run will not halt for the operator as D13's Bound says.
    - D13 puts its refusal of an approved copy without `agent_cache` in the start's resolution. D4's link and outside-value refusal sits there too.
    - Errors from the resolution come back through `tentConfinement` as "shuttle: resolve the tenter …: %w", with no `RefusalOperatorApproval` mark. Only `refusedStart` and `tenterreach.go` add the mark.
    - The driver halts for the operator only on that mark (`awaitsApproval`). An unmarked failed stop goes to the tackler or is handed back.
    - D10 keeps the mark on purpose; D13 does not say its refusal carries it.
  - Fix: D13 states that its refusal, and D4's, carry the `RefusalOperatorApproval` mark, and names the site that adds it.
  - Evidence: `internal/shuttleengine/tenter.go:159-161` and `:762-764`; `internal/shuttleengine/tenter.go:262-263`; `internal/sheddriver/driverules.go:343-358`; `internal/tenting/tenting.go:390-392`.

- **F-C**
  - Severity: LOW. Class: consistency.
  - Location: `_lym/discussion/decision-record.md:61` (D2 Bound).
  - Summary: D2's way forward for a home write no setting redirects is to "add that tool's variable to its row's tent block". But tenter passes only kept variables, so the variable also has to go into both policy copies' `env.keep` (D5, `:102`). D1 holds lym's copy equal to tenter's fixture, so that needs a tenter release first. The way forward as written leaves the variable dropped at the tent.
  - Fix: the D2 Bound names the `env.keep` entry and the tenter fixture release beside the tent-block entry.
  - Evidence: decision-record.md:51, :102, :234 (Constraints: tenter passes only `env.keep`).

- **F-D**
  - Severity: LOW. Class: consistency.
  - Location: `_lym/discussion/decision-record.md:257` and `:260` (Open risks).
  - Summary: the two Added-after-Discussion entries (`:215`, `:221`) answer Q13 and Q12 and say the next fixer drops the matching Open-risks question lines. Both lines are still there, and the support log's ledger still marks Q12 and Q13 open. The plan writer reads open questions that the entries have settled.
  - Fix: drop the Open-risks lines at `:257` and `:260`. Mark Q12 and Q13 resolved in the ledger, citing the entries.
  - Evidence: decision-record.md:217, :223, :257, :260; support-log.md:367-368.

- **F-E**
  - Severity: LOW. Class: consistency.
  - Location: `_lym/discussion/decision-record.md:267` (D4 criterion) and `:284` (D13 criterion).
  - Summary: both criteria say "the check start refuses", but D4 (`:81`) and D13 (`:207`) place the refusal in the start's resolution. The named test, `TestForAgent`, exercises `forAgent` (the resolution), not `checkStart`.
  - Fix: say "the start's resolution refuses" in both criteria.
  - Evidence: `internal/tenting/tenting.go:347-369` (`forAgent`); `internal/tenting/tenting_test.go:347`.

Tool calls:
1. grep for `MarkRefusal` callers, `OutdatedAgentPolicyWayForward` uses and `env.keep` tests in langtable and cmd/lym. The manifest lacked which refusals carry the operator-approval mark, and whether the tier-0 `env.keep` test D5 calls existing ("which stays") exists. None was found outside `sandboxhub`.
2. `sheddriver/driverules.go:340-365`. The manifest lacked how the driver treats an unmarked refusal.

No throwaway repositories created.
