```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency lens: checked whether the reworded bound in card 9 still agrees with the text around it and whether the plan states the bound anywhere else.

No findings.

The new bound fits card 9's two match forms. The first form lists the level constants, so any other constant falls outside it. The second form needs an operand named for a level, so a literal beside an operand without such a name falls outside it. A grep of `_lym/plan` found no other place that states the bound, so no twin was left stale. The sentence is still introduced by line 26, "It states the bound of that test, which parses without type information:", which reads correctly before it.

Tool calls:
- One grep of `_lym/plan` for "held by review", "package-local constant" and "bound of that test". My context held only card 9, so I needed it to find other places stating the bound.

Throwaway repositories created: none.
