# P0 Root: entries under no project

Rendered 2026-12-26 16:35 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T4 | **Record the operator's answer to each open risk in the threat model**<br>• Eleven risks move to Accepted risks in docs/security.md, four stay open as refused | [`accepted-risks-on-page`](design-accepted-risks-on-page.md) | darn · docs | landing · Finalize | neve | `A [1]` | 3m<br>3m | docs |

## Layer A (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Treat text from outside as data in every agent that reads it**<br>• The PR review session acts on trusted accounts' comments only | [`risk-unmarked-outside-text`](design-risk-unmarked-outside-text.md) | darn · solid | T4 |  |  | 3m<br>3m | landing, stencil |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T8 | **Refuse an issue edited after the operator vetted it**<br>• A vetting is bound to the comment count, so an edited text passes as vetted | [`risk-edit-after-vetting`](design-risk-edit-after-vetting.md) | darn · solid | T4<br>T5 |  |  | 3m<br>2m | board |

## Layer C (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T11 | **Refuse a push whose content holds a secret**<br>• The check reads file names only, and a raw push by the orch passes none | [`risk-secret-content`](design-risk-secret-content.md) | darn · solid | T4<br>T8 |  |  | 3m<br>2m | fabric |

## Layer D (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T12 | **Bound the key files an unknown caller can leave**<br>• Behind a Windows port proxy any caller leaves one key file per name | [`risk-peer-key-files`](design-risk-peer-key-files.md) | darn · solid | T4<br>T9<br>T11 |  |  | 3m<br>1m | farm |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>5h | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 6h<br>6h | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-weekly`](design-docs-check-weekly.md) |  | 6h<br>6h | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-weekly`](design-open-studies-weekly.md) |  | 6h<br>6h | docs |

## Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Merge the sandbox repositories into one with every language, sbone apart**<br>• **Parked**: not now (operator, 2026-12-25)<br>• One shared sandbox hub for all languages; the one-repository sandbox stays its own | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | P4 |  | 20h<br>1h | testkit |
