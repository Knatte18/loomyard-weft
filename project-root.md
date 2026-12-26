# P0 Root: entries under no project

Rendered 2026-12-26 15:01 UTC; every age below is as of then.
Under: [Board](README.md).

Owner `neve`

Autonomy **full** · Triage cadence **immediate** · Triage types **bug,enhancement,research** · PR setting **off** · Window _next_ (machine) · Max runs **14** · Account **A** · Tasks' account **auto**

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Give recurring notes a type of their own, chore, with handle letter C**<br>• Show recurring notes apart from ordinary notes, with their period, last filing and next filing | [`chore-note-type`](design-chore-note-type.md) | darn · solid | landing · Finalize | neve | `A [1]` | 34m<br>34m | board |

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U5 |  | **Accept or refuse each open risk in the threat model**<br>• docs/security.md lists fifteen open risks; each needs your yes or no | [`accept-open-security-risks`](design-accept-open-security-risks.md) |  | 4h<br>4h | docs |

## Enhancements (4)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E1 | L | `parked` **Run any seat on Codex in place of Claude**<br>• **Parked**: Codex is disabled; not now (operator, 2026-12-11)<br>• general Codex support: close or record each gap where a seat refuses or falls short on Codex | [`codex-engine-parity`](design-codex-engine-parity.md) |  | 2w<br>4h | codex, shuttle |
| E2 |  | **Fix the causes of the tests that failed and then passed at landing**<br>• Read the landings' flaky lists since the last round and fix the most frequent | [`flaky-tests-weekly`](design-flaky-tests-weekly.md) |  | 4h<br>4h | testkit, gate |
| E3 |  | **Check the docs against the code**<br>• Correct what docs say wrongly about code that changed since the last check | [`docs-check-weekly`](design-docs-check-weekly.md) |  | 4h<br>4h | docs |
| E4 |  | **Settle the oldest studies that still stand open**<br>• Set the status of at most ten open reports, and gather the choices that are left in one note | [`open-studies-weekly`](design-open-studies-weekly.md) |  | 4h<br>4h | docs |

## Features (1)

| # | Prio | Note | Slug | After | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F2 |  | `parked` **Merge the sandbox repositories into one with every language, sbone apart**<br>• **Parked**: not now (operator, 2026-12-25)<br>• One shared sandbox hub for all languages; the one-repository sandbox stays its own | [`sandbox-repos-merge`](design-sandbox-repos-merge.md) | P4 |  | 19h<br>10m | testkit |
