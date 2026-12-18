---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The fix asked to quote that NuGet fallback packages are never written, and what rustup says a proxy reads when CARGO_HOME moves. The fetched pages say neither: Microsoft Learn says PackageReference projects use packages directly from fallback folders, and rustup's book names RUSTUP_HOME and CARGO_HOME but nothing of a proxy's reads. The record quotes what the pages do say, and keeps one narrowed Open-risks line for rustup instead of claiming a documented answer."
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed
  - id: F20
    disposition: fixed
  - id: F21
    disposition: fixed
---

# Round 1 fixer report — discussion

All changes are in `_lym/discussion/decision-record.md`, plus one line of `_lym/discussion/support-log.md`.
F11 and F12 are `decision`-class findings that went to the parent, so this report leaves them out.

## Changes

- F1: D4 states the Codex mechanism.
  Prepare adds the per-hub cache from `internal/lymdirs` to the roots `readyHome` (`codexengine.go:391`) assembles, and `template.yaml` drops the two `~/.cache/lym-agent/` roots.
  The Bound now says a Codex session writes only its own hub's cache.
  The PATTERN-engine-parity line still points at D4.
- F2: the acceptance criteria now name tiers and existing tests:
  - D2: a tier-1 test beside `agentpolicy_hub_linux_test.go`.
  - D4 and D13: rows of `TestForAgent`, tier 0.
  - D5: rows of `TestForAgent` and `TestCodeRunConfinement`, tier 0.
  - D6: rows of `TestCodeRunConfinement`, `TestRunner_StartsSessionsInTenter` and `TestConfinement_Line`, tier 0, and of `TestConfinement_CheckProbesReads`, tier 1.
  The premise was checked: `TestForAgent` is tier 0 and holds both named rows, and `probe_test.go` is tier 1.
- F3: D6 names the two places the resolved `PATH` is built: `codeRunPath`, and the pane line, where lym writes the resolved value in place of `outerPathTail`'s `"$PATH"`.
  A Bound line covers a `PATH` entry the pane shell adds after the line is built.
- F4: D10 names `refusedStart` and tenter's refusal line (checked in tenter v0.12.0 `cli/command.go:571`).
  The Notes line about `missinglayer.go` is replaced.
  The criterion is now a row beside `ARefusedStartStartsNoSession`.
- F5: the TypeScript session setting stays for untented sessions.
  D5 states that a tent setting overrides a session setting of the same name in a tented start.
- F6: D4 says `createGoCachesAhead` takes the new source before Prepare.
- F7: D4's Bound now names tool config files under `DOTNET_CLI_HOME` and `CARGO_HOME`, and cargo's `build.rustc-wrapper`.
- F8: D9 states its estimate from the lock files on Neve.
  `lym-typescript` locks 102 npm tarballs, `lym-python` 7 uv packages, and one `lym-csharp` test project 14 NuGet libraries.
  At 300 bytes a request, a cold npm restore sends about 30 KB, against `session_bytes: 16384`.
  I took the fix's second option: the budget stays, and the Bound says a first cold restore past the budget is refused.
  The figure is an estimate, not a measurement; the Open-risks follow-up note for measuring stays.
- F9: in D13 the copy waits until every machine that runs the hub has the deploy, and the operator approves on each machine.
  The Bound adds that tented starts stay refused per machine until that machine approves.
- F10 (fixed differently, see the reason above): three Open-risks lines become Constraints:
  - the Microsoft Learn quotes on fallback folders and `NUGET_FALLBACK_PACKAGES`;
  - Neve's `~/.nuget/NuGet/NuGet.Config`, read here: only `nuget.org`, no credentials;
  - NuGet's home following `DOTNET_CLI_HOME`, from the string in `NuGet.Common.dll`;
  - rustup's book on `RUSTUP_HOME` and `CARGO_HOME`.
  The `FallbackFolderNotFound` line now says only that the SDK has such an error.
- F13: the C# bullet lists the literal-valued farm entries by name, `MSBUILDDISABLENODEREUSE=1` included as part of that literal group.
  It excludes the `{home}` and `{temp}` entries and puts `NUGET_PLUGINS_CACHE_PATH` beneath the agent cache.
- F14: D4 creates only the values that open with `{agent_cache}`.
  The Bound covers a subdirectory a session replaced with a link.
- F15: D10's Bound adds a copy approved without `required: true`, and a start nested inside a non-tenter sandbox (tenter v0.12.0 nested-starts document).
- F16: the probe also covers `lib/node_modules/npm/npmrc`. On Neve neither npmrc file exists under the fnm install.
- F17: Scope In now says the policy is taken from tenter's fixture. Scope Out lists tenter's own changes.
- F18: D6 records the `readlink -f` result observed on Neve.
- F19: D10's criterion adds a Review line for `required: true` in both copies.
- F20: D2 is retitled. It states that lym's own writes stay under its temp root through `lym-temp`, since `startTempDir` takes `TMPDIR` only directly under that root. D12's criterion names tenter's `TMPDIR` for a nested start.
- F21: an Open-risks line adds the Q13 question.

No test was added or changed, so nothing was red-checked; the artifact is a decision record.

Gate repair: the gate refused two citations as paths missing from this repository: tenter's network document in D9 and its nested-starts document in D10.
Both are tenter's documents, not files of this repository.
The record now names them as tenter v0.12.0's network and nested-starts documents with their section, in the record's existing form for tenter documents, without a path in backticks.

## Self-check

- fix-consistency, MEDIUM, D5's criterion said an untented session carries none of the tent settings, against the kept `npm_config_cache` session setting: fixed. The criterion now says no tent setting's value, keeps the TypeScript session setting, and names the row `SwitchOffStartsOutsideAnInstalledTenter`.
- fix-consistency, LOW, Scope In named only the Codex template: fixed. It now names `readyHome` too.
- fix-consistency, LOW, the Notes line about Go cache creation was stale: fixed. It now names `createGoCaches` in `grantssections.go` and both callers.
- fix-consistency, LOW, the support log's D2 tier disagreed with the record: fixed. The log line notes the move to tier 1.
- fix-claims, MEDIUM, and fix-way-forward 6, LOW (merged), D9's "halts for the operator" had no code site, and raising a budget needs re-approval: fixed. The restore now fails until the operator raises the budget in the approved copy and approves again on each machine.
- fix-claims, LOW, and fix-proposal 1, MEDIUM (merged), an untented Codex session could write the cache, and a missing root could be handed over: fixed. Prepare adds the root only while tenting is on and once the folder exists.
- fix-proposal 2, LOW, and fix-way-forward 4, LOW (merged), one `TestForAgent` row cannot compare two hubs: fixed. The row pins the value built from the row's hub.
- fix-proposal 3, LOW, the untented clause of D5 had no test: fixed, in the fix-consistency MEDIUM change above.
- fix-proposal 4, LOW, D10 left the `RefusalOperatorApproval` mark unstated: fixed. D10 keeps the mark, so the run halts for the operator.
- fix-way-forward 1, MEDIUM, `TestForAgent` cannot reach a check-start refusal: fixed. D4 and D13 now make the refusals in the start's resolution, where the older-policy refusal already lives.
- fix-way-forward 2, MEDIUM, D13's refusal pointed at a copy D13 now orders later: fixed. The way forward names the copy and the per-machine approval once every machine has the deploy.
- fix-way-forward 3, LOW, the link bound named no actor and overstated the failure: fixed. A link that resolves nowhere fails until the operator removes it from a host shell; one that resolves to a directory takes writes there, still bound by the tent's grants.
- fix-way-forward 5, LOW, the pane-line row tests only the writing, not the resolution: fixed. D6 names `sessionPath` as the place a session's value is computed, and the criterion adds `TestRunner_StartsSessionsInTenter` rows.

Every fork returned a report, and no fork created a throwaway repository.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None reached this round.
