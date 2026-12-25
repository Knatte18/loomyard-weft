```yaml
lens: fix-code-correctness
outcome: reported
```

Task: correctness check of the code the fix changed (fix-code-correctness lens).

**LOW: `internal/hubgeom/cellkeys.go`, `FindUncarriedOffCells` comparison `old, found := held[name].(string); !found || old != saved[name]`**

- **What is wrong:** an `@off` entry whose held value is not a string is reported as changed even when the save leaves it untouched.
- **Concrete case:** an uncarried `beam.yaml` holds `autonomy_cells: {queue-move@off: }` (null, or a number), and the editor save changes only `max_runs`. `held[name].(string)` gives `found == false`, so `queue-move@off` is listed and the whole save is refused and rolled back (or kept in staging).
- **Why it matters:** the docstring says it returns names "that a save adds or gives another verdict". The inline comment "The verdicts compare as text" does not match the code, which never converts to text.
- **Possible change:** compare presence and `fmt.Sprint` of both values.
- **Reach:** only a malformed entry triggers it, and the user can still delete the line in the editor.

I ran the other changed paths with concrete inputs and found no wrong result or broken caller:

- **`editOne` and `copyStagedToHub` refusals:** an absent file before the save, an unparsable file before or after, the hub file and the worktree file.
- **`admitCellWrite` new signature and guard:** both callers, a layer that does not resolve, and a guard that errors or refuses.
- **`CurrentCellKeys`:** the whole-map key, duplicate keys and a file that does not read.
- **`readFile` join:** carried and uncarried files, and refused entries.
- **`ownWritesKeepingCellMarker`:** beam.yaml unwritten, written by the walk, rewritten by another process and removed.

The parent's red run showed each new test failing with its fix broken.

No further tool calls made, and no throwaway repository created.
