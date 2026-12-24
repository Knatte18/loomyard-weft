```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F4, F6 and F7 change set against its surroundings.

Sets left unchecked: none. For F3 I searched the board config builders by name only and did not read the loom, adopt, retro, ideengine and dobby-triage callers of `boardengine.LoadConfig` to confirm that none lets a user set `draft`.

**LOW**: `_lym/landing/summary.md` (lines 14-16 and 22), the change description, is now stale after F3 and F2.
- It says "The entry then has a run status, and the board refuses to set it to `draft`" and "The refusal covers every entry with a run status".
- `checkRunDrafts` now also refuses an entry whose status was cleared or replaced by another word while batten's status file is neither done nor cancelled. The new `internal/hubboard/rununfinished.go` reads that file, and it counts an unreadable one as a run.
- The description names none of this.
- Line 15 also offers `lym tender pause` without the new condition that the pause needs the run's pair.
- If the fixer edits this file, the rules require `lym loom validate-description` afterwards.

No other findings. Board help text (`internal/boardcli/cli.go:806`), `internal/boardengine/doc.go`, the `KindBusy` users and the `ClaimStart` test stand-ins agree with the change.

Tool calls, one line each:
- Grep for `boardengine.LoadConfig` and `hubboard.Config(`: my context did not list the other board builders that could need the `RunUnfinished` seam.
- Grep for draft-refusal wording in `internal`, `docs` and `contracts`: I had not seen the help text or other documents that describe the refusal.
- Grep for `KindBusy` causes: my context held only the constant's comment, not its other descriptions.
- Grep for `ClaimStart` in `internal/battencli`: needed to confirm that no other test scripts the claim.
- Grep of `_lym/landing/summary.md`: the change description was not in my context.
