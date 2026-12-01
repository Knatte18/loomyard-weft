# The board's account column, lym board list --text's resolved account, the accounts doc and the glossary line

`account-board-column-docs` · Task · feature, board, cwd, docs, heddle · draft

Decision record: [Sketch](decision-account-board-column-docs.md)

Depends on: [`project-chain-settings`](design-project-chain-settings.md)

Filed from the Sketch `board-entry-claude-account`.

Takes: entry-account-field's Task.Account; project-chain-settings' board-chain lookup with its source place; account-rows-at-launch's rows; hubgeom.BeamModes (beammodes.go) and boardengine's README render (render.go) and beam modes; boardcli's --text listing (text.go); docs/reference/claude-accounts.md; the glossary internal/heddleengine/glossary.md.
Delivers: D11 whole: the README's account column with each task's, note's and plain project's own value, the root row's prime value and each beam's own value under BeamModes' rule, a beam absent on the rendering machine showing none; lym board list --text shows D2's resolved value marked inherited when it comes from above, and for a task with a row on this machine the row's account when it differs from the resolved value or the row says auto. D12 but its PATTERN background clause (project-chain-settings): docs/reference/claude-accounts.md rewritten for numbered directories, the three values, inheritance up the project chain, the auto pick, the fixed-account wait and the limit rule, naming neither weights nor pins; the README's board fields name account; the glossary gains D12's account line.
Exports: Nothing other parts read.

The part changes these packages:

- internal/boardengine (about 200 changed lines)
- internal/boardcli (about 200 changed lines)
- internal/hubgeom (about 100 changed lines)
- docs (about 120 changed lines)
- README.md (about 20 changed lines)
- internal/heddleengine (about 10 changed lines)
