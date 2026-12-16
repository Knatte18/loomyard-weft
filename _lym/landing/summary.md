# Keep PATTERN rules out of git as PATTERN.local.md, rendered by heddle

A committed `PATTERN.md` and `pattern/` show in a repository that it is developed with LLMs.
A repository can now keep the same rules out of git, as heddle entries that render into `PATTERN.local.md` at every worktree's anchor.
The committed form works as before, and a repository may have both.

## What changes

- **The local form.**
  `internal/pattern/local.go` defines one file: an overview of entry lines grouped by topic, then each background under a heading of its entry's ID.
  Prompts get only the overview part, as they do for `PATTERN.md`, and the background links name headings in the file.
- **Reading both.**
  `pattern.ReadRules` gives the committed overview followed by the local one, and `Directive` inlines that.
  The growth checks of the overview keep reading the committed form alone, since a branch never holds the other.
- **Storage.**
  Heddle gains the `pattern-file` target.
  Each entry holds one PATTERN entry as markdown: an optional topic line, the entry line and the background.
  The store refuses a malformed line, a slug that is not the lower-cased ID, a second target, rule text over 280 characters and an overview over 16 KiB.
- **Exclusion.**
  `PATTERN.local.md` joins the template's `fabric.warp_exclude`.
  The reinterpretation that adds template paths to a hub's own list has a new ID, so hubs that ran the earlier one take this path too.
- **Moving a repository.**
  `lym heddle import-pattern` copies `PATTERN.md`, its topics and its background files into the store in one write.
  It changes no repository file; removing the committed files is a commit of the user's own.
- **Adding a rule from a task.**
  Finalize writes the PATTERN changes a decision record declares for local entries into the store, after the parent-side merge and before the push is handed on.
  It then renders every worktree.
  The plan gate no longer asks for a card that carries such an entry, and the stencils and specs say which entries are local.

## Design decisions

- **One file rather than a directory beside it.**
  It needs one exclude path and one heddle target, and a removed entry leaves no stale background file.
- **The committed text wins when both forms define an entry.**
  That text travels, is reviewed and reverts with the code.
  It also makes the move safe: between the import and the commit that removes `PATTERN.md`, each worktree reads every rule once.
- **Where a declared change goes.**
  An entry the store holds is changed there.
  A new entry goes to the store only when the repository commits no `PATTERN.md` and the store already holds PATTERN entries; otherwise it belongs to `PATTERN.md`.
- **A failed store write does not stop a landing.**
  The code is already on the parent branch, so the orchestrator gets a notice that names the way forward.
  The write is idempotent, so a landing that is stepped again repeats it safely.
- **LoomYard's own `PATTERN.md` stays committed.**
  The import verb is the script for moving it; running it changes the hub's shared store, so that is left to the operator.

## Limits

- Reverting a landing commit does not revert a local entry; it is set back with `lym heddle set`.
- The store is shared by the whole hub, so a task that lands on a beam changes the rule for every worktree before the beam itself lands.
- A declared change carries rule text only. A changed entry keeps its topic and background, and a new one starts without either.
- The import leaves out prose that is neither a topic heading nor an entry line.

Two groups of functions moved so that files at their length limit did not grow:
the strand seams from `landingdeps.go` to `landingstrands.go`, and two landing writes from `finalize.go` to `finalize_handoff.go`.

The new tests cover parsing, rendering, reading both forms, the store's refusals, the import, the landing write and the plan gate's exemption.
They compile and vet cleanly, but had not been run when this description was written.

## Merge danger

**Door:** one-way
**Blast radius:** pattern
