# Card 9 — pattern-docs-note

**Edit:**
- `PATTERN.md`
- `pattern/PATTERN-fabric-boundary.md`
- `pattern/PATTERN-fabric-core.md`

**Create:**
- `pattern/PATTERN-bolt-squash.md`

**After:**
- `2-squash-fold-rule`
- `4-realign-reflog-expiry`
- `5-bolt-squash-verb`
- `7-dobby-daily-squash`

**Intent:** Carry the record's PATTERN changes and file D9's board note.

`PATTERN.md`: replace the `PATTERN-fabric-boundary` line under `## Fabric and git` with this line, and add the `PATTERN-bolt-squash` line after it:

```
- `PATTERN-fabric-boundary` — Running git on warp or weft: only `internal/fabricengine`, in-process; destroying only in its `destroy.go`, hub writes via a hub `os.Root`, store gc, repack, reflog and archive-tag expiry only in `housekeeping.go`, the board branch's history rewrite only in `boltsquash.go`. (test) — [background](pattern/PATTERN-fabric-boundary.md)
- `PATTERN-bolt-squash` — Rewriting Bolt's board branch: only fabric's daily squash, where the root is not owned elsewhere and the squash switch is on; trees kept and checked, pushed leased on the tip it read; a Bolt realigns onto a rewrite only from its last-held tip's twin or a folded day. (test) — [background](pattern/PATTERN-bolt-squash.md)
```

The overview stays under the headroom line: the two lines add about 400 bytes to an overview well below it.

`pattern/PATTERN-fabric-boundary.md`: its opening rule line repeats the new overview rule text.
Its `## Git through fabric` Rule line takes the new rule text: reflog expiry joins housekeeping, and the board branch's history rewrite is only in `boltsquash.go`.
The rule the old overview line carried, the fabric membership, import and knows-nothing rules, stays in its `## Fabric isolation` section, enforced by `TestFabricProduction_ImportsNothingAboveFabric` and `TestFabricTests_ImportNothingAboveFabric`;
the fabric vocabulary section, which is about naming fabric, warp and weft, is unchanged.
Its `### Store housekeeping` section says that housekeeping also expires, after a Bolt's realign, the reflog entries of the board branch, its tracking ref, the Bolt worktree's HEAD and in the two-repository layout `refs/remotes/origin/HEAD`, dropping only entries no tip reaches and pruning nothing.
That section's opening sentence names the reflog expiry after a realign beside gc, repack and the archive-tag delete.
Its bullet that housekeeping is no destructive primitive now says that housekeeping drops at once the reflog entries no tip reaches after a realign, and otherwise only those past git's default expiry.
Its `### Destruction chokepoint` section names `boltsquash.go`'s allowlisted leased push.

`pattern/PATTERN-fabric-core.md`: its `Execution stays in the engine` bullet that a destructive action runs only through `internal/fabricengine/destroy.go` names the one exception, the board branch's leased history push in `internal/fabricengine/boltsquash.go`, as the declared `PATTERN-fabric-boundary` text states it.

`pattern/PATTERN-bolt-squash.md`, shaped as `pattern/PATTERN-file-length.md` is: the heading, the rule text, a `## Rule` section and an `## Enforcement` section.
The rule section states the rule: only `internal/fabricengine/boltsquash.go` rewrites the board branch, run only by the prime dobby with `fabric.bolt_squash` on where the root is not owned elsewhere;
the rebuild reuses every tree and is checked before a push leased on the read tip; and a Bolt realigns onto a rewrite only from its last-held tip's twin or a folded day.
The enforcement section names the tests: `TestPlanBoltSquash`, `TestCheckSquashedChain` and `TestBoltSquashRule` in `internal/fabriccore`, `TestRealignVerdict` there for the realign rule,
`TestBoltSquash_FoldsOriginAndRealignsBothClones` in `internal/fabricengine`, `TestSquashBoardDaily` in `internal/dobbyengine`,
and the destructive guard in `cmd/lym/destructiveguard_test.go`, which allows the leased push in `boltsquash.go` alone.

Board note (D9): file one note, never a task, with `lym board upsert`, kind `note`, the one label `enhancement`, slug `weft-archive-tag-expiry`.
Its title asks to expire the `archive/` tags of weft on origin.
Its body says that the `archive/` tags hold 181.3 MiB of weft history no branch reaches, measured on 2026-12-11 against weft's origin;
that PATTERN-pair-remote keeps every `archive/<slug>/*` tag on origin forever, since only housekeeping expires local tags;
and that an expiry of those tags on origin is a larger saving than the board branch's squash.
It waits on no other entry.

**ImpactSummary:** Two overview lines and the background files of the fabric-boundary, fabric-core and bolt-squash entries change; the overview's checker reads the new background link, and no code changes.

**Commit:** 9: Record the board squash in PATTERN and note the archive tags
