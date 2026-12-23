```yaml
lens: fix-claims
outcome: reported
```

Task: fix-claims lens, checking the factual claims in the fix's added or rewritten sentences against HEAD.

1. **MEDIUM**: `06-leave-block-and-forget.md`, the added sentence "With `FarmAll` set nothing bound to the machine drops, so the text names no `--farm-for`".
   - "Nothing bound to the machine drops" is false. `TrustOrch` is bound to the entry too, and block and forget drop the entry whether or not `FarmAll` is set.
   - The same card says "`Dropped` says which of `Farmed` and `TrustOrch` the entry held" and "Both verbs print what they dropped". The overview says both flags are bound to the machine's `Peer` entry and go with it.
   - An implementer could read the sentence as dropping the report of lost orch trust on a farm-for-all machine.
   - The premise should be only that no farm coverage drops.

2. **LOW**: `11-wsl-status-feed.md`, the added `PATTERN-lym-files` instruction "says there that any WSL machine that gets the Windows script holds it, where it says a farm machine in WSL".
   - In `pattern/PATTERN-lym-files.md`, the sentence after that one is "It holds there the farm window's script `netdirs.FarmWindowScriptName` too".
   - Widening the first sentence to every WSL machine that gets the script makes the second claim that a send-only machine holds the farm window script.
   - The card's feed form has "none of the steps for the memory, the farm user, the SSH port or the farm window".
   - The instruction needs to keep the farm window sentence limited to a farm machine.

No throwaway repositories created. These other added claims held: the `pkill` path and farm user name, the AES handshake's "learns before a proof" bound, the own-user policy path and the file `reportQueue` watches, and the `Admission` value 6.

Extra tool calls:
- Read `scankit.Options` and `Walk`: the context did not show what the removed-verbs guard scans.
- Grepped `lymnet` for process-group and namespace flags: the context did not show whether killing the server's processes ends its runs.
- Grepped `scankit` for nested-module skipping: the context did not show whether the guard reaches `lymnet`, and nothing shows it being skipped.
