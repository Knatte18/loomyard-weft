# Name the accepted form in gate test's --tier and target refusals

Two `lym gate test` refusals left the caller to find the accepted form by trial.
Each now names it, so the next try succeeds.

## A --tier word that is no number

`--tier` was a plain int-slice flag, so `--tier tier3` failed with the flag parser's own `strconv.ParseInt` error.
The flag now takes a `tierFlagValue` (`internal/gatecli/cli.go`), which parses the same comma-separated numbers and appends them in the order typed.
A word that is no number is refused with the number form as the way forward.
When the word is a tier's name, the example carries that tier's number:

```
invalid argument "tier3" for "--tier" flag: --tier takes a tier number, and "tier3" is none; way forward: pass the number alone, as in --tier 3 for tier3, then re-run the same command
```

Any other word gets tier0 as its example.
The refusal comes from flag parsing, so it runs before hub resolution, like the other flag-shape refusals.
`tierNamePrefix` now names the `tier` word that `tierName` and the refusal share.

## Targets that no listed tier's command takes

Explicit targets beside tiers whose commands hold neither `{targets}` nor `{test_targets}` were refused, naming only dropping the targets or naming another tier.
A caller who wanted one test still had to learn that the filter goes after `--`.
When every such command holds `{args}`, the refusal now also names that form, with the call's own tiers:

```
... way forward: drop the targets to run tier0 whole, or select tests by a filter after "--" in their place, which fills each command's {args}, as in lym gate test --tier 0 -- <a filter selecting the tests>, or name with --tier a tier whose command takes targets, then re-run the same command; ...
```

When some listed command holds no `{args}`, the clause is left out, since such a command takes no words after `--`.
The filter placeholder names no language's syntax, since the tier commands differ per language.

## Tests

- `TestGateTest_RefusesBeforeResolvingTheHub` gains a row for `--tier tier3`.
- The `planTierRuns` refusal table's exact message for targets on a whole-running tier now holds the filter clause.
  A new row pins the message without it for a command holding no `{args}`.

The package doc of `internal/gatecli` names both refusals.

## Merge danger

**Door:** two-way
**Blast radius:** gate
