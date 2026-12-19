Fixed both blocking findings, each by rewording an Intent that meant a fixture's card, not a plan card:

- `dependency-undeclared/12-planglyph-two-flows`: "with card 1 bound" is now "with the fixture plan's first card bound".
- `dependency-undeclared/16-planparser-rewrites-table`: "such as one starting at card 5" is now "such as one whose card numbering starts at 5".

`lym loom validate-plan --lens-review` returns `ok: true`.
It still lists the informational `create-new-unit` findings, which I left because they are not failures.
