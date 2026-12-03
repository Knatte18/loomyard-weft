```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the fix commits (adba501ae, aac1168cf).

**Unchecked findings:** none.
- F1 was disputed and has no applied change; my searches covered its held-lock wording.
- F2 is not a set beyond its one site. No live comment still says `SpawnSync` logs every failed spawn.
- F3 and F4 are covered below.

**Findings:**

1. **LOW**: `internal/boardengine/doc.go:106`, the stale twin of the F4 and F3 wording.
   - The `SetOwners` paragraph of the package doc still says "a push a held lock keeps deferring is refused naming `lym board sync`", with no exception for a claim.
   - `SetOwners` also writes claims, and a claim whose push stays deferred now returns nil (`ownerset.go`, `pushOwnerCommit`, `if claim { ... return nil }`). The `SetOwners` doc says "refused the same way, bar a claim's", and `doc.go:447-448` states the claim exception.
   - Neither the branch nor the fix touched this line. A qualifier such as "bar a claim's" would close it.

2. **LOW**: `internal/boardengine/doc.go:447` and `internal/boardengine/ownerset.go:135`, siblings of the F3 log line.
   - F3's premise is that a claim's push also stays deferred on an uncommitted change on a replayed path, with no lock held. The fix removed the lock cause from the log line only.
   - `doc.go:447` still says "The one exception to that wait is a run claim whose push a held board lock still defers after its retry", but the code takes that exception for any deferral still standing.
   - `ownerset.go:135` also names only the held lock. The `pushOwnerCommit` doc ("A claim whose second push is still deferred") is already cause-neutral.

**F4 set:** I found no other live text under `internal` or non-research `docs` saying a held board lock yields a `board-claim` stop or a claim refusal. `docs/research/autonomy/stop-classes-2026-11-27.md:68` mentions "held lock" but is a dated measurement record, so it is not a finding.

**Tool calls:**
- grep for `SpawnSync(` and claims about its logging: my context lacked the other callers and comments.
- `git grep` tying claims to held locks or deferrals: this was F4's set search, but its output was too large to use.
- narrowed `git grep` of live text for held-lock wording with claim or defer terms: needed because of that overflow.
- `git grep -B14 -A2` around `doc.go:106`: my context held only `doc.go` from line 420.

No throwaway repositories created.
