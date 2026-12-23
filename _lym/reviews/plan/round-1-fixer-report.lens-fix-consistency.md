```yaml
lens: fix-consistency
outcome: reported
```

My task: check that the fix's change set agrees with its surroundings (fix-consistency).

**LOW: card 11, the new `PATTERN-lym-files.md` paragraph (`11-wsl-status-feed.md`)**
- **Problem:** widening the Windows-script sentence to "any WSL machine that gets the Windows script" also widens the sentence after it, about the farm window script.
- **Evidence:** `pattern/PATTERN-lym-files.md:138-141` reads "On a farm machine in WSL it also holds the Windows script … It holds there the farm window's script … too". Card 11 says the feed form has "none of the steps for the memory, the farm user, the SSH port or the farm window". After the edit as worded, "there" would cover machines that hold no farm window script.
- **Fix:** the card should also say that the farm window's script is held on a WSL farm machine alone.

I found no other disagreement among the changed cards, the new card 8, the overview and the cross-references.

Extra tool calls:
- `lymnet/farmserve/prune.go`, lines 50-75: my context lacked the body of `writtenPolicy`, which card 5 now re-signs. Its missing-file check is compatible with the change.
