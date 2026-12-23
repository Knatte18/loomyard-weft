# Retro script: read every account's transcripts, fail when none is found

`tools/retro/retro.sh` read one transcript root, `~/.claude/projects`.
Sessions that ran under a numbered account were missed, and the script wrote empty tables and exited 0.

What changes for the user of the script:

- It reads `~/.claude/projects` and the `projects` directory of every `~/.claude-account<n>`, and merges the sessions of one run.
  A transcript found under several roots is read once, as its most recently written copy.
- It exits 1 when no named run has a transcript, and names the roots it read.
  The files made from the run records alone are still written.
  When only some of the runs lack transcripts it still exits 0 and lists them in `missing.jsonl`.
- An unknown cost is `null` in `sessions.jsonl` and `usage.jsonl`, where it was 0.
  `figures.md` leaves it out of the cost medians and the cost outliers, and shows it as `unpriced`, or `$x + unpriced` in a run's sum.
- `figures.md` prints a fork's whole id, since the first eight characters are `agent-` and two more.

The retro task's stencil names the numbered accounts' transcript directories, and asks for a session as `figures.md` names it.
The report of 2026-12-23 and its index entry record that proposal 1 is acted on; the study stays open for the other five.

## Design decisions

- The script finds the accounts by their directory names under the home directory, not through the account registry.
  This can include an account that is no longer registered, which is harmless:
  only transcripts of the named runs' worktrees are read.
- `PROJECTS` still overrides the default, and now takes several roots separated by colons.
- Unpriced sessions are left out rather than priced from their token counts, so the script needs no price table.
  `tools/tokencount` remains the source for costs.

## Not run

The tests were not run.
The script itself was run over three landed runs, `tent-out-1-exits`, `farm-window-says-nothing` and `model-bench-5-6`, and found transcripts for all three;
over a run name that does not exist it exited 1.

## Merge danger

**Door:** two-way
**Blast radius:** retro
