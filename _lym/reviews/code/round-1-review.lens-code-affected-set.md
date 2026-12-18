```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. I traced everything outside the touched lines that the diff's changes force, and found no BLOCKING or MEDIUM gaps, two LOW findings and one point for the handler to rule on.

**Per change, the set found**

1. **New verb `lym beam root-drive`** (`internal/beamcli/rootdrive.go`, registered in `cli.go`).
   - Covered:
     - `cli.go` registers the verb.
     - `beamcli/doc.go` has the verb list and a `# root-drive` section.
     - README.md, docs/overview.md (beam bullet and the Root-drive line) and the glossary carry the verb.
     - The integration test exists.
   - The board entry asks to update places that say only `lym adopt` changes how a beam is driven. I searched every `.go` and `.md` naming self-driven or root-driven, plus contracts/ and plugins/. No remaining text claims adopt is the only way.
   - Other places that name the adopt direction still read correctly and need no change: `orchcli/refusal.go:53-64`, `beamcli/create.go:250`, `docs/overview.md:1111`, `adoptcli/doc.go:15`, `adoptcli/cli.go:29`.
   - `plugins/ly/skills/board/SKILL.md:241` says a task's owner "moves only through `lym adopt`". Root-drive clears a beam's recorded owner, but it refuses whenever the worktree above is owned elsewhere, so the effective owner never changes machine. The sentence stays true.
   - PATTERN-refusal-way-forward binds only the webster, shed and loom packages, so beamcli is not bound. The new refusals name ways forward anyway, and none names a denied form.
   - PATTERN-hub-events: see finding 2.
2. **`OwnerRequest.RootDrive`, its `planOwnerWrite` branch and its `ownerWriteMessage` text** (boardengine).
   - Covered: the field doc, `boardengine/doc.go:66`, `TestOwnerWritePlan` rows, and a refusal row in `TestOwnerAndHoldWrites_RefuseABadRequestBeforeTheBoard`.
   - The other `SetOwners` callers pass no RootDrive and are unaffected.
3. **`stopOrch` now tolerates `reedengine.ErrNoSession`** (`internal/orchcli/stop.go:126`).
   - Callers: `beamDown` (`stop.go:62`), which `lym beam stop`, `lym beam root-drive` and the hub stop use; the second `stopOrch` call at `stop.go:159`; and the `lym orch stop` verb.
   - The doc comment on `stopOrch` was updated.
   - Not covered: the `lym orch stop` verb's user-facing Long text, at the `stopCmd` Long string in `stop.go` (finding 1).
   - `orchcli/doc.go` has no stop/no-session statement to update.
   - The `rootdrive_integration_test.go` flow, a hubforge hub with no reed session, reaches the tolerant path, so the path has a test.
4. **Commits** (`git log` over the range).
   - No `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers.
   - Commit d80e61df is titled `fix:` but has no body and no Root-Cause trailer. The record asks for a feature, not a bug fix, so the rubric requires no trailer.
   - The change description (`_lym/landing/summary.md`) does not mention the orchcli change. I leave that to the scope lens and the handler.
5. **Declared PATTERN changes**: the directive declares none, and the diff makes none. Nothing to raise.

**Findings**

1. **LOW · consistency** · `internal/orchcli/stop.go`, the `stopCmd` Long string (about lines 137-145).
   - `lym orch stop`'s help still says only "An untracked or unrecorded strand reports removed: false rather than an error". Since d80e61df, a worktree with no reed session also reports `removed: false` instead of an error, and the help doesn't say so.
   - Evidence: the updated `stopOrch` doc comment at `stop.go:118-119` versus the unchanged Long text in the same file.
   - Fix: add the no-reed-session case to the Long text.
2. **LOW · consistency** (handler to judge) · `internal/beamcli/rootdrive.go:201`, through `boardengine.SetOwners`.
   - The root-drive owner write records no hub event. PATTERN-hub-events (`pattern/PATTERN-hub-events.md`, "Written at the choke point") wants an event for a board write that changes an entry, or at the verb's one call site.
   - This gap is older than the diff: `ownerset.go` records no events, and `adoptcli` does not import `hubevents`, so adopt's owner write has the same gap.
   - So this is inherited, not introduced. I rate it LOW rather than BLOCKING; the handler should decide whether the new verb's choke point should record an event.

Tool calls:
1. Grep of self-driven wording across `.go` and `.md` files: my context lacked the full set of docs naming how a beam is driven.
2. Grep of that wording in specific docs and in contracts/stencils: to check for stale "only adopt" wording outside the diff.
3. Read `pattern/PATTERN-hub-events.md` and `pattern/PATTERN-refusal-way-forward.md`: these background files had not been read.
4. Grep of hubevents use in boardengine and adoptcli, of contracts/plugins wording, and of orchcli docs and tests about no session: to fix the hub-events and orch-stop affected sets.
5. Grep of `boardengine/events.go` functions: to see whether owner writes emit events.

No throwaway repositories created.
