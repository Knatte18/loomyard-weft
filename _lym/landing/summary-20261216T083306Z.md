# Refuse positional words on `reed attach`

`reed attach` ignored any positional word.
A misplaced request for help, as in `reed attach help` or `reed attach -- --help`,
therefore booted the worktree's session when none was up and handed the terminal to tmux.

The verb now declares that it takes no positional arguments.
A stray word exits 1 with the usual JSON error, `unknown command "help" for ...`,
before anything is resolved, booted or attached.
Words added to a shortcut that ends in `reed attach` are passed on to it, so they are refused there too;
a shortcut's earlier steps have run by then.

## Design decisions

- `reed attach --help` needed no fix: it already prints the help and starts nothing.
  `docs/research/area-trial-lyt.md` reported that it attaches, but the trial's own output of that call is the help text.
  The report's finding is corrected, and its preamble and index entry say so.
  The attached client it described was most likely the operator's own; that is not proven.
- The refusal uses cobra's `NoArgs`, as the package's other verbs without positional arguments do, so its wording matches theirs.
- The new case is a row in the existing test of unknown commands.
  Its rows now run from a temporary directory outside any repository,
  so a verb that wrongly accepts the word fails the test without reaching a real session.

## Merge danger

**Door:** two-way
**Blast radius:** reed
