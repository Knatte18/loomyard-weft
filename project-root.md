# P0 Root: entries under no project

Rendered 2026-12-11 08:48 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence _batch_ (default) · Triage types _bug_ (default) · PR setting **off** · Window _next_ (machine) · Max runs **6** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **The gate prebuilt store prunes a binary a live gate run still uses** | [`prebuilt-prune-live`](design-prebuilt-prune-live.md) | darn · solid | landing · Finalize | neve | `B [2]` | 2h<br>50m | gate, landing |
| T11 | **Sandbox doc says the board lives in a GitHub wiki**<br>• docs/sandbox-hub.md still describes Millhouse wiki records; lym uses the weft repository | [`sandbox-doc-wiki-stale`](design-sandbox-doc-wiki-stale.md) | darn · docs | landing · Finalize | neve | `B [2]` | 1h<br>47m | docs |
| T12 | **A fresh TypeScript task worktree has no node_modules, so npx fetches strangers** | [`ts-worktree-no-node-modules`](design-ts-worktree-no-node-modules.md) | darn · solid | Darn-Write | neve | `B [2]` | 51m<br>47m | gate, shuttle |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T13 | **A fresh clone warns that the build changed what the new hub config means** | [`fresh-hub-reconcile-notice`](design-fresh-hub-reconcile-notice.md) | darn · light |  | 1 |  | 51m<br>47m | config, fabric |

## Research (2)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| R1 | L | `parked` **Probe a Codex session web call before a Codex web hook**<br>• **Parked**: Operator hold (2026-12-07): waits until Claude account A2 has run out; Codex is to be looked at then | [`codex-web-hook-probe`](design-codex-web-hook-probe.md) |  | 4d<br>3d | codex, claude |
| R3 |  | **Measure Code-Review cost per run after the cache and lens cuts, once loomyard runs have landed**<br>• Re-run reviewspend.py over runs started after 9f3c9b021 once enough loomyard runs have a Code-Review. | [`review-spend-after-cuts`](design-review-spend-after-cuts.md) |  | 16h<br>16h |  |

## Enhancements (7)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E6 |  | **Set gate.farm.toolchains to send uv and node on the loomyard hub** | [`farm-uv-go-tiers-followup-1e9e5f`](design-farm-uv-go-tiers-followup-1e9e5f.md) |  | 3d<br>23h | gate |
| E7 |  | **A TypeScript tier cannot reach a farm from neve: system node, no pairing** | [`ts-farm-node-toolchain`](design-ts-farm-node-toolchain.md) |  | 51m<br>51m | gate, farm |
| E8 |  | **No TypeScript comment, testing or build skills for agent sessions** | [`ts-language-skills-missing`](design-ts-language-skills-missing.md) |  | 51m<br>51m | shuttle |
| E9 |  | **A new TypeScript hub needs its gate, lens and farm config typed by hand** | [`hub-language-setup-by-hand`](design-hub-language-setup-by-hand.md) |  | 51m<br>51m | config, gate |
| E10 | L | **A new hub board has no feature type, so a feature task is refused** | [`new-board-no-feature-type`](design-new-board-no-feature-type.md) |  | 51m<br>51m | board |
| E11 |  | **A task that asks its writer to wire a sandbox hub is refused at the clone** | [`trial-writer-cannot-wire-hub`](design-trial-writer-cannot-wire-hub.md) |  | 51m<br>51m | fabric, loom |
| E13 |  | **Exit note on the fresh restart after a late resume refusal** | [`orch-exit-resume-followup-299ff4`](design-orch-exit-resume-followup-299ff4.md) |  | 32m<br>32m | orch |

## Done (1)

| # | Entry | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- |
| T9 | **The sync field counts from the last empty ledger, not the oldest unpushed work**<br>• Board pushes succeed but the board ledger entry never clears while runs go, so sync shows a day | [`sync-field-never-clears`](design-sync-field-never-clears.md) |  | 1h<br>47m | fabric, cli |
