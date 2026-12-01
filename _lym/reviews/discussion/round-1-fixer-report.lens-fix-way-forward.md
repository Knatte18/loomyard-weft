```yaml
lens: fix-way-forward
outcome: reported
```

The fix-way-forward lens checked every refusal, way forward, row and test the fix introduced. Two findings are MEDIUM and one is LOW.

1. **MEDIUM. D1's added refusal ("refuse a number the hub's `claude.accounts` does not list on the writing machine, naming `lym config claude --layer machine` to register it") can point the wrong way.** On a shared board, the machine making the write may not be the entry's owner machine. Runs and worktrees live on the owner machine (`PATTERN-owner-machine`, Constraints), so the owner's list is what decides.
   - If the writing machine lists only `1` and the owner lists `1` and `2`, a valid `2` is refused. The only way forward named is to register `2` on the writing machine.
   - That grants this hub account 2 on a machine where the operator chose not to register it. The added entry wants such a hub to have "no way to reach account 2", so the way forward works against the ruling.
   - The refusal should also name the other route: write from the owner machine, or leave the check to D5 at worktree creation on the owner machine.
   - Evidence: the D1 text, the Constraints bullet `PATTERN-owner-machine`, and the added entry's Decision and Rationale.

2. **MEDIUM. D5 now refuses a launch for an unlisted number, "naming `lym config claude --layer machine` to register it", and D6 runs the same checks. For an existing worktree, registering is the wrong way forward.**
   - The case: a worktree's fixed row, or the prime's or a beam's `beam.account`, names a number the operator has since dropped from the hub's `claude.accounts`. Every launch there is refused, and the only way forward named is to register the number again, which undoes the operator's removal.
   - The refusal should also name moving off the number:
     - for a task worktree, `lym claude account set &lt;registered value or default&gt;`, run as D10 now describes;
     - for the prime or a beam, changing `beam.account` in that worktree's `beam.yaml`.
   - Evidence: the D5 sentences "A number the hub's `claude.accounts` does not list stops the resolution…" and "D6's launch resolution runs the same checks", D10's `set`, and D6.

3. **LOW. D2's added `beam.account` refusal for a beam not on this machine offers "make the beam's worktree on this machine" as a way forward.** Under `PATTERN-owner-machine` a beam's worktree lives on its owner machine, so that way forward may not be available. The refusal also reaches every reader of D2's lookup, including D11's `lym board list --text` and the dobby lookup `dobbyengine.LookupAccount`.
   - The record doesn't say whether `--text` fails or marks the entry when the refusal fires, so on a machine that lacks some beams the listing can be stopped.
   - Setting `account` on the task's own entry stays reachable.
   - Evidence: the D2 beam bullet, D11's `--text` sentence, D3's `dobbyengine.LookupAccount`, and the Constraints bullet `PATTERN-owner-machine`.

Tool calls beyond context: none.
