```yaml
lens: fix-consistency
outcome: reported
```

no findings

Lens fix-consistency, over the three fix commits `41d9eef7d`, `5e7c1fa04` and `36cb5b7d5`.

- **F2 text, twin check.** The only mentions of the guard-test fix rule are `webster-body-implementer.md:77-78` and the rewritten rule at `:122-124`. Lines 77-78 send a card-gate failure to the rule "in this card's own change", and the rewritten rule now says that. The batch-gate half still points to step 6's ` (fix)` commit. No other stencil or spec carries a copy of the old wording.
- **F3 deletion.** The deleted bullet in `PATTERN-test-speed.md` has no remaining reference, and the neighbouring guard bullets don't depend on it.
- **F1 row.** The new call follows the `writeCardKeys(true)` batch call and uses the `--gate card` shape that the `writeCardKeys(false)` row at `:681` uses. The two rows differ only in the expected tier and guard groups.

Tool calls: 1. I ran one grep over the repo's md and go files for the old rule wording and the deleted bullet's phrases, because my context held only the stencil span I'd been shown, not other stencils or specs that might carry twins.
