```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round-1 change set (the study's four edits and the change-description edit).

**LOW**
- **Changed text:** `docs/research/farm-dotnet-live-trial.md`, the new Runs note "L3's restore, build and test times were not separated: its log reports every project up to date for restore and gives no build time, …".
- **Summary:** the note's restore clause repeats the note directly below it.
- **Evidence:** the next bullet already says "Every later run found the projects up to date for restore", and L3 is one of those later runs. The new fact is only that the log gives no build time, just each test assembly's own duration.

No other disagreement found:
- The flags added to the "Every call was …" sentence match the table's Tier and Host asked columns, and the calls in the trial's session records as the parent extracted them.
- The reworded denial sentences agree with "Its cause was not traced", "What would let the trial run" and the change description's "The cause on Septim was not traced".
- The generalised `-trimpath` quote matches both the tier0 and tier2 run logs.
- The change description's warm-transfer wording now matches the study's "F2 sent none and almost no tree".
- The `docs/research/README.md` index entry needs no matching change.

Outside this change set: "Every later run found the projects up to date for restore" also covers F1 and F2, where `dotnet` never started. The fix did not touch that text.

Tool calls:
- One `grep` of `docs/research/README.md`, `internal/farmlisten` and `internal/farmserve` for the index entry and the .NET toolchain send and unpack path, because my context held neither the index entry nor those .NET sites.

I created no throwaway repository.
