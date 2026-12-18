```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the fix round's change set for consistency with its surroundings (fix-code-consistency lens).

Sets left unchecked: none.

1. **LOW**: F2's change to `contracts/orchrole/orch-role.md:393` has a twin that was left unchanged.
   - **Where:** `internal/heddleengine/shipped.json:96`, the shipped `lym-orch-rules` entry, which targets `orch-prompt`.
   - **What:** it still says "its work runs only where the board shows it running, as the board policy's Tasks rule says."
   - **Why it matters:** this is the same kind of pointer F2 fixed. It names the rule by description, not by verb or spec, and `PATTERN-one-job-text` requires one of those. The board policy now lives in topic specs, so it should name the verb, probably `lym board policy tasks`.
   - **Not verified:** which topic spec holds that rule (`tasks`, `benches` or `notes`). Check this before editing.

Outside the lens: `docs/overview.md:566` also words the "stays open on GitHub and off the board" rule. It is human-facing documentation that the fix did not touch, so I do not count it as a finding.

The searches for F1, F3 and F5 found no other stale member.

Throwaway repositories created: none.

Tool calls (6):
- `git grep` for "off the board": the context did not show the other sites wording F1's rule.
- `git grep` for pointers to the board policy by description: the context did not show F2's other sites.
- `git grep` for "no cell", "role text" and "board-policy skill": the context did not show other statements of F3's rule.
- `git grep` for "SpecName names" comments: the context showed only part of `specs.go`.
- `git grep` and `git log` on `shipped.json`: the context did not show whether it is shipped text or whether this branch changed it.
- `git grep` around `shipped.json:96`: the context did not show that entry's slug or target.
