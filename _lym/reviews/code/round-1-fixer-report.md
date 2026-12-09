---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

## Changes

All eight findings share `report.md`, so they landed in one commit, `006db75be`; the self-check fixes are `c94f3251a`.
No test was added or changed, so no red-check applies.

- **F1**: `spend.py` prices the re-write excess and the fork-miss excess at each message's own lifetime split through `price_parts`.
  The Totals block prints total, one-hour and main-session one-hour cache-write tokens (535.3M, 154.2M, 0.0M).
  The report drops "every message requested the five-minute lifetime" and states that the one-hour writes are all in fork transcripts.
  Section 5 names both multipliers (25 and 12.5 at five minutes, 40 and 20 at one hour).
  The fork-miss table is $562.78, 10.1% (was $344.77), the re-write table $182.32, 3.3% (was $178.28).
  Section 8 now ranks the fork-miss fix third ($563, 10.1%) and the darn writer fourth; the lede and the change description follow.
- **F2**: `read_file` counts a compact summary only when its date is in the window and only once per entry uuid across transcripts.
  Hub orch compactions are 56 (was 239), the `~/.claude` orch 24 (was 102), the account1 orch 26; writers are 19.
  Lines on compaction counts and "compact 24 times in three days" are updated.
- **F3**: `Session.first_seen` records the earliest assistant timestamp before the window check, and section 7's filter uses it.
  The rerun gives the same 409 runs, $2.28, $1.84, 19.4%, $11.74 and 9.6 sessions per run: no run had started before the window among the transcripts the script reads.
  The lede says `A writer run`.
  The per-run comment no longer promises a filter the table does not apply.
- **F4**: the restart sentence names the reviewers as costliest ($12.95 over 126) and the bouncer as most numerous (135).
- **F5**: the high-effort list names `pr-reviewer`, `sampler`, some Sonnet `discussion-burler-review` seats, the hub agent `temp` and the hub-level arbiter.
- **F6**: Sonnet is half of Opus on input, writes and output, and the same $0.20 on cache reads.
- **F7**: the method line says the script produces every table but the sampled fan; the fan is read by hand from `ly:git-repo-compact-followup-6c90cf:code-burler-review` under `~/.claude-account2`, 2026-12-08.
- **F8**: the change description says re-writes cost $182.32 in all, about $151 of it after idle gaps past the five-minute lifetime (the idle-gap rows printed sum to $150.84).
  `lym loom validate-description` passes.

`lym loom lint-comments` passes.

## Self-check

- fix-code-correctness: returned a report, no findings.
- fix-affected-set: returned a report, no findings.
- fix-consistency, LOW: the change description listed the 8.1% saving before the 10.1% one it outranks. Fixed: reordered.
- fix-proposal, LOW: same ordering in the change description. Duplicate of the above, fixed.
- fix-proposal, LOW: the run-start filter sees only transcripts modified since the day before the window. Fixed: the report states that scope.
- fix-proposal, LOW: the method and section 5 sentences said all fork writes are one-hour, which the output does not show. Fixed: they now say the week's one-hour writes are all in fork transcripts and none in main sessions.
- fix-proposal, LOW: "three Code-Review fans sampled" was traceable for one fan only. Fixed: the report and the change description say one fan sampled by hand.

## Disputed

None.

## Deferred

None.

## Rulings

None.
