```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code the F1/F2 fix changed (fix-code-correctness lens).

no findings

Traced by reading, with no further tool calls:

- **`dropOldest`:** it captures `owed`, `watch` and `changed` by reference, and `watch` is still written back to `watches[slug]`.
- **Failed-post branch:** it reads `owed[0].Before` before slicing, so it behaves as before.
- **Age drop with two aged lines:** the first drop restores nothing. The second restores the reading of the first line, so the current stop is owed again.
- **Run resumed or landed before the age drop:** restoring the older reading owes nothing for a running child at stops level, or for a landed run.
- **Tests:** the parent's red-check run shows both changed rows failing with their code broken. The age row's added "nothing posted at the drop" check would also catch removal of the age drop itself.

Further tool calls: none.
