# One hub supports several languages

`hub-several-languages` · Note · feature, gate, config, farm

Depends on: [`several-languages-research`](design-several-languages-research.md)

## Operator decision (2026-12-25)

A hub should support several languages. The operator already has such a hub on OSL46.

## What exists

- Each tier in `gate.tiers` has its own command, `dir`, counter and filter, so one hub can run tests of several languages.
- `language.skills`, `language.rename_tools` and `language.rename_checks` are lists and can name several languages.
- `gate.farm.toolchains` sends the farm the toolchains of more languages than the hub's own.

## What is missing

- `gate.scoper` names one language for the whole hub.
  The scope of a change is computed for that language alone, so the tests of any other run whole or by targets named by hand.
- `gate.build` is one command for the whole hub.

## Proposal

- A tier may name its own scoper and its own build; without them it takes the hub's, so a hub of one language changes nothing.
- A change then runs, for each language, only the tests it reaches there, and none where it touches nothing of that language.

## To find out first

- What else reads `gate.scoper` as the hub's one language, such as the farm's toolchain and packages, test-first checks,
  refused raw test commands, the shell guard and the cost baselines.
- How the setup on OSL46 looks and what is awkward there today. Ask the operator; never read NORCE's code or data for it.
