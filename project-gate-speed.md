# P2 Make the gates fast again

Rendered 2026-12-19 09:38 UTC; every age below is as of then.
Under: [Board](README.md).

[`gate-speed`](design-gate-speed.md) · Age 2d · Lane `fast` · Owner `neve`

Find what makes the gates heavy, cut it, and keep the test rule in one place

The gates have grown heavy again; `internal/fabricengine` went from under 20 s back over 60 s.
The project measures where gate time goes, states the few-broad-tests rule once for every reader, and prunes the heaviest packages.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (3)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T3 | **Copy loomcli's test hubs from shared hubforge templates** | [`hub-templates-loomcli`](design-hub-templates-loomcli.md) | darn | Darn-Write | neve | `A [1]` | 7m<br>7m | gate, testkit |
| T7 | **Copy battencli's test hubs from shared hubforge templates** | [`hub-templates-battencli`](design-hub-templates-battencli.md) | darn | Darn-Write | neve | `A [1]` | 7m<br>7m | gate, testkit |
| T9 | **Copy boardengine's test hubs from shared hubforge templates** | [`hub-templates-boardengine`](design-hub-templates-boardengine.md) | darn | Darn-Write | neve | `A [1]` | 6m<br>6m | gate, testkit |

## Ready (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T16 | **Cut the sleeps in internal/farmlive's tests** | [`farmlive-test-sleep`](design-farmlive-test-sleep.md) | darn |  | 1 |  | 6m<br>6m | gate, testkit |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T1 | **Read llm driver strand state from a file in battenshed: skip idle probe passes and fix the late-strand revive** | [`dobby-pass-wave-followup-0ae4d0`](design-dobby-pass-wave-followup-0ae4d0.md) | darn · solid | T14 |  |  | 12h<br>12h | dobby, batten |

## Draft (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T15 | `draft` **Copy fabriccli's test hubs from shared hubforge templates** | [`hub-templates-fabriccli`](design-hub-templates-fabriccli.md) | darn |  |  |  | 6m<br>6m | gate, testkit |

## Enhancements (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| E3 |  | **Measure dobby pass process starts and CPU per hour after deploy** | [`dobby-pass-wave-followup-004f87`](design-dobby-pass-wave-followup-004f87.md) |  | 1d<br>14h | dobby, batten |
