# P4 One hub supports several languages

Rendered 2026-12-26 15:22 UTC; every age below is as of then.
Under: [Board](README.md).

[`hub-several-languages`](design-hub-several-languages.md) · Age 19h · Owner `neve`

Each test tier gets its own language and build, so a change runs only the tests it reaches in each language

A hub holds several languages, and a change runs only the tests it reaches in each of them.
Languages may lie in separate folders or mixed in one, and a hub of one language notices nothing.

## Operator decisions (2026-12-25 and 2026-12-26)

- A hub should support several languages.
- Design A of `docs/research/hub-several-languages.md` is chosen: a tier may name its own `scoper` and `build`, and without them it takes the hub's.
- A source file of another language of the hub is skipped before landing. Landing runs every tier whole.
- The rest is left to the orch. The study's task 1 is therefore no task of its own: `gate-scope-per-language` carries its rule.

## How it ends

A trial in a sandbox hub that holds two languages, C# one of them, on a lym that has every part installed:
a task in each language and one across both, from start to landing.
File it once the parts are deployed.
The merge of the sandbox repositories, `sandbox-repos-merge`, comes after.

The operator has such a hub on OSL46. Never read its code or data; ask them how it is set up where a part needs it.

## Any combination (operator, 2026-12-26)

The rule holds for every language lym supports and every one it is extended with later, together with any other in one hub, more than two included, and any of them may be the one `gate.scoper` names.
The code reads the languages from the language table and keeps no list of its own.
The hub on OSL46 holds C# and Python, but nothing is built for that pair alone.

Tasks are grouped by dependency layer and notes by type.
An entry waits only on the open entries it names under After, so the entries in one layer can run in parallel.

## Running (1)

| # | Task | Slug | Recipe | At | Owner | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T5 | **Let a tier name its own scoper and build**<br>• Two new tier keys, and the hub's languages derived from the tiers | [`tier-names-its-language`](design-tier-names-its-language.md) | darn · solid | starting · Worktree-Create | neve |  | 44m<br>43m | gate, config |

## Layer A (3)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T6 | **Choose the tests of a change per language**<br>• Each tier derives its own targets, so no tier gets another language's targets | [`gate-scope-per-language`](design-gate-scope-per-language.md) | darn · wide | T5 |  |  | 43m<br>43m | gate |
| T7 | **Read every language of a hub outside the gate**<br>• Shell guard, session settings, cache trimming, machine setup, lenses and glyphs | [`hub-languages-around-gate`](design-hub-languages-around-gate.md) | darn · solid | T5 |  |  | 43m<br>43m | config, lenses, process |
| T9 | **Send a farm run in its tier's language**<br>• Toolchains, packages and the bar follow the tier and not the hub | [`farm-run-tier-language`](design-farm-run-tier-language.md) | darn · solid | T5<br>T2 |  |  | 43m<br>18m | gate, farm |

## Layer B (1)

| # | Task | Slug | Recipe | After | Queue | Account | Age<br>Revised | Labels |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| T10 | **Test-first per language, and add a language to a hub**<br>• A fix counts as tested in its own language, and a preset adds tiers beside the first | [`second-language-setup`](design-second-language-setup.md) | darn · solid | T6 |  |  | 43m<br>43m | gate, config, docs |
