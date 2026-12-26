# P0 Root: entries under no project

Rendered 2026-12-26 18:15 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **B**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (2)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Keep a dev build away from the desktop launchers**<br>• A dev build that starts one hub rewrites every desktop launcher to itself, so a click on another hub starts that hub with the dev build. | [`dev-build-leaves-launchers`](design-dev-build-leaves-launchers.md) | darn · light | landing · Finalize | neve | `B [2]` | 22m<br>22m | desktop, dobby |
| T11 | **Refuse a push whose content holds a secret**<br>• The check reads file names only, and a raw push by the orch passes none | [`risk-secret-content`](design-risk-secret-content.md) | darn · solid | Code-Burler-Fix | neve | `B [2]` | 1h<br>1h | fabric |

## Layer A (2)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T7 | **Refuse a dev build that would rewrite a hub it was not meant for**<br>• A dev build started in a hub that is not its sandbox reconciles and commits that hub's config; it is to refuse instead. | [`dev-build-spares-other-hubs`](design-dev-build-spares-other-hubs.md) | darn · solid | T5 |  |  | 19m<br>19m | config, dobby |
| T12 | **Bound the key files an unknown caller can leave**<br>• Behind a Windows port proxy any caller leaves one key file per name | [`risk-peer-key-files`](design-risk-peer-key-files.md) | darn · solid | T11 |  |  | 1h<br>1h | farm |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | `draft` **Check the caret before Enter at the folder-trust screen**<br>• A lost arrow key makes lym confirm "No, exit" at the trust screen, and the session dies at launch | [`trust-screen-enter-unchecked`](design-trust-screen-enter-unchecked.md) | darn · light | T13 |  |  | 0m<br>0m | claude, shuttle |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>7h | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 7h<br>7h | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-weekly`](design-docs-check-weekly.md) |  | 7h<br>7h | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-weekly`](design-open-studies-weekly.md) |  | 7h<br>7h | docs |

## Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Merge the sandbox repositories into one with every language, sbone apart**<br>• **Parked**: not now (operator, 2026-12-25)<br>• One shared sandbox hub for all languages; the one-repository sandbox stays its own | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | P4 |  | 22h<br>3h | testkit |
