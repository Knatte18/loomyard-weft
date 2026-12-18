# burler: render the guard call by scoper, hand design findings to parent

Two fixes in the burler fix half.

**The `--guards` call.**
`lym gate test` refuses `--guards` under every `gate.scoper` but `go`,
yet the `source` fix-scope rules told every fixer that green is a `--guards` call, with the exception in a trailing sentence.
The rules are now rendered from the hub's gate config, through the new `burlerengine.Geometry.GuardsAccepted`.
Where the flag is refused, the fixer is told to run `lym gate test` with neither the flag nor a target.

**A `design` finding no fix round can build.**
A fixer could only dispute or defer such a finding, so it could close with no ruling.
On a round that routes findings to the parent, the fixer can now give it the new disposition `to-parent` with a reason.
The parent then rules on it as on a `decision`-class finding, including through `lym loom circling continue --in-scope`.

Closes #482
Closes #483

## Design decisions

- A handed finding keeps the class `design`.
  A later finding that `carries` it stays with the parent, even if a later fixer defers it,
  until the parent rules it in scope.
- A round whose review holds a handed finding, or one carrying it, escalates with cause `decision`, not `budget`,
  inside the soft-cap window too, because the budget brief lists ids only and would drop the fixer's reason.
- An open BLOCKING ledger entry for a handed finding still counts against a parent's accept,
  since the accept check leaves out only `decision`-class entries.
- Where the segment's Bouncer does not escalate decisions itself, the fix producer sends the handed findings to the parent.
- A missing or unreadable gate config counts as refusing `--guards`, because a call without the flag runs under every scoper.
- A binary without this change refuses a fixer-report holding `to-parent`, so a revert does not make such a report
  readable.

## Merge danger

**Door:** one-way
**Blast radius:** shed
