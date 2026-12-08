---
round: 1
focus:
  - "Board entry's Expected against the default config: trace a `finalize` call with no `diff_only` tier and no `gate.risk.low_paths` under the dotnet scoper, and settle whether a change with a small impact closure narrows the landing gate as the entry asks."
  - "'A slow tier runs at landing only when the closure reaches one of its test classes': trace `assignShare` and the share handling for a share that selects no test, or none of that tier's classes under its own `filter`, with and without `shared_build`; settle whether the tier still runs, runs whole, or fails on zero discovered tests, per scoper (dotnet, python, typescript)."
  - "'A change that touches project files, shared types or high-risk paths still runs every landing tier whole': follow a high-risk change and a shared-type change through `DiffOnlyTiers`, `--tier0-base`, `--diff` and the computed scope in `internal/gatecli/scope.go`, and settle which tiers can still run narrowed."
  - "`diffOnlyRisk` in `internal/gatecli/scope.go`: settle what happens when `taskChangePaths` cannot read the change or finds no parent branch, whether its base and path set (renames, deletions, untracked files) match the base the narrowing derives from, and whether an unranked result can narrow a change `gate.risk.high_paths` should have kept whole."
  - "`narrowTiersByDir` against the go branch of `narrowDiffOnlyTiers`: settle whether it handles shares already in `sc.tiers`, `covers` between tiers, green carry and green-entry writing, the recorded scope form, the inert-only case and a cancelled or failing derivation correctly."
  - "The low-risk move applies to every key of scope `all`, under the go scoper too: check which keys and callers that reaches besides `finalize`, whether the entry licenses it, and whether `narrowsAllForm` consumers and the guard step stay consistent."
  - "`FlagDiffOnlyNarrowing` in `internal/gateslot/reinterpret.go`: settle whether it flags exactly the hub files whose behaviour changed (scoper absent or defaulted, no scope-all key, go hubs with `low_paths`) and whether each way-forward command works as written."
  - "Prose left behind by the change: search `internal/gatecli`, `internal/gateslot`, the config template and spec, and any docs for statements that `diff_only` narrows only under go or that `gate.risk` moves only `own` and `diff` keys; check `_lym/landing/summary.md` claims, including its Design decisions and Merge danger, against the code."
---

Seed focus for round 1.
The entries on the board entry's Expected section come first, since the record holds no other decisions to measure against.
