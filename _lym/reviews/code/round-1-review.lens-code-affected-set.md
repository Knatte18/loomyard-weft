```yaml
lens: code-affected-set
outcome: reported
```

My lens was code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered:**
- **`ActionReleaseDraft` row** (its `full` cell moves from `lym` to `orch`, and its text changes): `stopclass_test.go:147` is covered. The overview's rendered table row at `docs/overview.md:2366` matches the renderer text, covered. `item.go:80` `rowOf` covered, `item_test.go` DraftOffer row covered. The `triageLine`/`sweepLine` callers use `ActionDarnFromTriage` and are not affected.
- **`releaseDrafts` → `offerDrafts`, `release`/`dropRelease`/`releasedLine` removed, `refusedReleases` removed:** the only caller, `mailbox.go:37`, is covered. The doc comments in `mailbox.go`, `doc.go` and `module.go` are covered. No other Go reference is left.
- **`released <slug>:` notice line removed, now a `[autonomy] draft-offer <slug>:` line:** `orch-role.md:66-67` describes `[autonomy] <kind> <slug>: <path>` generically, covered. `contracts/orchrole/role-slack.md:22` still cites "a released line" as its example of a status line, and nothing produces one any more. Not covered.
- **New kind `KindDraftOffer` and stencil `autonomy-kind-draft-offer`:** it is registered in `stencils.go` (embed plus registry entry), covered. `stencilkit` seeding is used by the release test, which passes through `writeForward`, covered.
- **Relay record field `offered`:** the record is tolerant and `internal/state` rewrites it, and no doc or other reader names it, covered.
- **Triage wording** ("lym releases every draft task" becomes "draft offer"): `triage.go` lines, `dobbyengine/doc.go:698`, `intake_test.go:606`, `triageagent_test.go:353`, `role-triage.md:33,46`, `autonomy-kind-triage.md`, `beam-template-triage-agent.md:44`, `board-policy.md`, `overview.md:505,951`. All covered.
- **The untracked rendered copy `.claude/skills/board-policy/SKILL.md:42`** still says "lym sets every draft task's `depends_on` and releases it". It is excluded through `.git/info/exclude` and heddle re-renders it from `board-policy.md`, so it is not the diff's to fix. Not a finding.
- **The new stencil's `lym board set-deps` instruction against the CLI:** `internal/boardcli/cli.go:1283` says set-deps *replaces* the whole `depends_on` list. Not covered (see finding 1).
- **PATTERN entries touched** (`PATTERN-autonomy-table`, `PATTERN-autonomy-module`, `PATTERN-config-key-names`): the table row is changed in stopclass and the overview renders it. The offer goes only through the module's `dispatch` at verdict orch, which is full only, where the route is lym. Config keys are named in full. Covered. The directive declares no PATTERN changes, so "Declared PATTERN changes landed" finds nothing.
- **Commit message:** it carries a `Root-Cause:` trailer, which names the defect the diff removes (the module's own mechanical release write). It has no `Pattern-Departure:` or `Loosened-Check:` trailers. The removed assertions on release lines, `depends_on` writes and drop events belong to the removed behaviour, which the decision record asks to remove. Covered.

**Findings**

1. **MEDIUM**, class `design`, at `contracts/stencils/autonomy/autonomy-kind-draft-offer.md:11-12`.
   The stencil tells the orch to "set its `depends_on` with `lym board set-deps`", naming only the module-label tasks and the entries the body says must land first. set-deps replaces the whole list, so an orch following the stencil literally drops the draft's existing `depends_on` entries. The offer line lists them as "`<slug>` depends on …", but the stencil never says to keep them.
   Evidence: `internal/boardcli/cli.go:1283` ("set-deps subcommand: replace the depends_on list") and `:1302`, and the stencil's lines 11-12.

2. **LOW**, class `consistency`, at `contracts/orchrole/role-slack.md:22`.
   It gives "a released line" as its example of a status line that stays in the pane. The diff removes the module's `released <slug>:` notice, the only producer of such a line, so the example names a line that no longer exists.
   Evidence: `role-slack.md:22`. A grep for `released %s` in non-test Go under `internal` finds no producer. The removed `releasedLine` is at `release.go` diff lines 412-450 (old).

I created no throwaway repositories.

Tool calls:
1. Grepped orchrole/overview/orchengine for item-kind lists and read `role-slack.md` 15-30 and the orchrole "released" mentions, to find docs naming the removed released line, which my context lacked.
2. Grepped Go for any remaining `released <slug>` producer, plus the orch-role Slack section, kind-stencil registry users and overview release wording, to confirm whether `role-slack.md`'s example still had a source.
3. Read `orch-role.md` 237-252 and its `[autonomy]` mail description, plus overview relay-record mentions, to check the orch role's handling of the new line kind.
4. Grepped tests enumerating item kinds or `autonomy-kind-` stencils, to check for a kind-list test the new kind would need to join.
