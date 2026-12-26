# Let a gate tier name its own language and build step

A hub could name one language, in `gate.scoper`, and one build step, in `gate.build`.
A tier in `gate.yaml` may now set its own `scoper` and `build`, so one hub can hold tests of several languages.
This is part of design A in `docs/research/hub-several-languages.md`: tasks 2 and 4 of its list.
The other tasks are left to do, such as per-language scope derivation and farm runs in a tier's language.
A tier without the keys takes the hub's values.

The hub's languages are derived by `Config.HubLanguages`: the row of `gate.scoper` first, then each other one a tier names.
The code that chooses between them reads the language table and names no language.

## A tier of another language

- A computed, `--base` or `--card` call runs it whole.
  A computed or `--base` diff that changes only files `gate.inert_paths` matches still runs none of it,
  and the tier's `watch_paths` still apply.
- It gets none of the hub language's extras, such as guard tests, held or watched tests, nested Go modules and Go notices.
  Guard tests marked for its number are named on stderr as left unrun, and a `marked` scope refuses them.
- `lym gate red-first` runs only tiers of the hub's language, and cannot judge a key that has none.
- `covers` may join only tiers of one language; the config load refuses other pairs.
- When `tier0` is of another language, the lowest tier of the hub's language supplies the module and guard directory.
  Under `--gate batch` it is also the tier that runs the packages depending on the cards.

## Build steps

Build steps with the same command and directory are one build, which a call runs once.
They must agree on `env` and `timeout_min`, else the config is refused.
A failed build blocks only the tiers that use it, and a tier's own build is reported as `build of tier<N>`.
The same distinct steps apply on the farm, in the green record, in the red-first checkout and in the unused-imports check.
The unused-imports check keeps a removal only when each build step of the touched languages passes.

Each tier line given to writers now ends with the tier's language, in a hub of one language too.

## To check by hand

- A `--gate batch` key that lists neither the lowest tier of the hub's language nor one covering it
  runs the higher tiers over the cards' packages alone, so no tier runs the dependent packages
  (`ownPackageTiers` in `internal/gatecli/scope.go`).
- Each language row's own scope derivation is tested beside tiers of other languages for the `--base` form only
  (`TestScopeDerivations_LeaveEveryOtherLanguagesTierWhole` in `internal/gatecli`).
- When some directory already holds the installed packages, `lym gate red-first` runs a tier's own build
  only if the tier has a changed test to run and neither its `dir` nor the worktree root holds them
  (`ensurePackages` in `internal/gatecli/redfirstcheckout.go`).

## Merge danger

**Door:** two-way
**Blast radius:** gate
