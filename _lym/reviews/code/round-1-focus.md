---
round: 1
focus:
  - "internal/lymcwd/enforcement_test.go and internal/fslink/linkcalls_enforcement_test.go: do the new directory-prefix keys
    (`docs/research/platform/landlock-trials/`) match the way scankit matches an `Entry` key,
    or do the earlier entries name a single file? Settle whether the scans pass for every trial file and run.sh,
    and whether the Idea's cap 'no lym code changed' licenses these two test edits."
  - "docs/research/platform/landlock-trials-2026-12.md against data/*.txt: does each claim about what a trial saw
    (holds, DIFFERS, open) match the recorded run output line for line,
    including the claim that every assumption the trials reached holds while two trials carry DIFFERS lines from faults in the trial code?
    Check that no assumption listed as holding rests on a check the faulty trial never made,
    for instance the nested domain's reach to an outer socket in socket-grants."
  - "The seven programs under docs/research/platform/landlock-trials/*/main.go against the Idea's seven questions (items 1-7):
    does each binary try its question, and are the D-numbered claims in the report tied to what the binary does?
    Look for logic errors in the ruleset set-up, ignored errors, and a check that reports `holds` without testing the property."
  - "docs/research/platform/landlock-trials/run.sh: does it keep to the Idea's constraints
    (own temporary directory outside every hub, never inside a tmux server, each trial run twice, no hub process restricted),
    and does its cleanup and tmux refusal work?"
  - "Idea cap: one machine, the seven binaries, each run once and repeated once.
    Does the diff stay inside it (threads-seccomp built with cgo on and off), and does anything restrict a lym or hub process?"
  - "docs/research/README.md entry and the report: the repository's own rules for research docs,
    and whether any added document names the tooling that wrote it (board, Sketch, decision record, `lym board get`)
    rather than the repository's own subject."
  - "_lym/landing/summary.md claims against the diff: 'No lym code changes', the run count, the Merge danger `two-way` / `docs` call,
    and the statement of the open questions."
---

The diff is a research change: seven standalone programs, a run script, recorded data and a report.
There is little lym code to review, so the weight lies on whether the report faithfully reflects the recorded runs
and on the two allowlist edits to existing tests.
