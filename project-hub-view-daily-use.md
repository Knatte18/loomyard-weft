# P6 Make the hub view a page the operator uses daily

Rendered 2026-12-26 15:29 UTC; every age below is as of then.
Under: [Board](README.md).

[`hub-view-daily-use`](design-hub-view-daily-use.md) · Age 21h · Owner `neve`

The operator clicks through it once; the orch turns the list into a few tasks

## Aim

The hub view, `lym view open`, becomes a page the operator uses daily.
`docs/hub-view.md` describes it as built.

## State (2026-12-25)

- The operator has hardly used it.
- The Board and Costs layouts have never been opened in a browser, and opening the Runs layout in one stands as a check to do by hand.

## Plan

`hub-view-walkthrough` gives the operator's own list of what is wrong or missing.
The orch gathers that list in a few tasks of this project.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Operator steps (1)

| # | Prio | Note | Slug | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- |
| U2 |  | **Click through the hub view and say what is wrong or missing**<br>• The orch opens it and writes the tasks from what the operator says | [`hub-view-walkthrough`](design-hub-view-walkthrough.md) |  | 21h<br>21h | report |
