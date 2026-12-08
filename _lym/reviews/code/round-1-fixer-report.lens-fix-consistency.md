```yaml
lens: fix-consistency
outcome: reported
```

**Task:** check that the fix's change set agrees with its surroundings.

**1. MEDIUM: `PATTERN.md`, `PATTERN-pair-remote` entry line, "rescues refusals"**
- The line was shortened from "rescues refused branches" to "rescues refusals", which states behaviour the code does not hold.
- `pattern/PATTERN-pair-remote.md` says "A refused push leaves its record and notice and stops the pusher until the record's way forward clears it."
- Rescue branches are for a branch that origin moved, rewound or no longer has, or for a run origin ended. A refused push is not rescued.

**2. LOW: same line, "a pusher sends records then code"**
- The shortening dropped "unawaited background" from the always-inlined rule. The review asked only for the archive-tag clause to change.
- The background file's summary still says "one background pusher per target", and its "Push both sides" section says "no transition waits for it". A reader of the index no longer learns that the push is not awaited.
- Both findings can be met within the 280-character cap by trimming words elsewhere in the line.

**3. LOW: `internal/fabricengine/housekeeping.go`, file header, "Once a day per store it deletes the local archive tags…"**
- The F5 change makes `compactStore`, which drops the tags first, run a second time on a day when a geometric repack is followed by the first idle removal.
- So tag expiry is no longer once a day per store. The added line "The pruning full gc also runs once a day…" mentions only the gc.

I found no other stale twin. These agree with the change:
- the `PATTERN-fabric-boundary.md` bullets
- the `remove.go` doc comment
- the `config.go` and `template.yaml` bounds
- the callers of `remoteTagsUnder`
- the `PATTERN-pair-remote` rule body
- the change description

Throwaway repositories created: none.

Further tool calls:
- One grep over `internal`, `pattern`, `PATTERN.md`, `plugins`, `contracts`, `cmd` and `README.md` for other statements that archive tags are kept, and for "unawaited". My context had not searched all of these for that wording.
