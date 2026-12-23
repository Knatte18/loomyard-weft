# Retro script: read every account's transcripts, fail when none is found

`tools/retro/retro.sh` read one transcript root, `~/.claude/projects` by default.
It missed sessions that ran under a numbered account, wrote empty tables and exited 0.

What changes for the user of the script:

- It reads `~/.claude/projects` and the `projects` directory of every `~/.claude-account<n>`, and merges the sessions of one run.
  A transcript found under several roots is read once, as its most recently written copy.
- It exits 1 when no named run has a transcript, and names the roots it searched.
  The files made from the run records alone are still written.
  When only some of the runs lack transcripts it still exits 0 and lists them in `missing.jsonl`.
- An unknown cost is `null` in `sessions.jsonl` and `usage.jsonl`, where it was 0.
  `figures.md` leaves it out of the cost medians and cost outliers and shows it as `unpriced`.
  A run's cost is unknown in part when a usage record holds no price or a main session has no usage record;
  it then reads `$x + unpriced`, or `unpriced` when none of its costs is known.
- `figures.md` prints a fork's whole id, since the first eight characters are `agent-` and two more.

The script also reads all usage records of a run with one `git show`,
so that the `tools/retro` test's process count stays within its cost baseline.

The retro stencil names the numbered accounts' transcript directories, says which copy of a transcript to read,
and asks for a session as `figures.md` names it.
The report `retro-20261223-153109` and its index entry record that proposal 1 is acted on;
the study stays open for the other five.

## Design decisions

- The script finds the accounts by their directory names under the home directory, not through the account registry.
  This can include an account that is no longer registered, which is harmless:
  only transcripts of the named runs' worktrees are read.
- `PROJECTS` still overrides the default, and now takes several roots separated by colons.
- Unpriced sessions are left out rather than priced from their token counts, so the script needs no price table.
  `tools/tokencount` remains the source for costs.

## Check by hand

- The `Root-Cause:` trailer for this defect stands on commit `24ae15978`,
  not on `658db8da8`, which makes the main change to `tools/retro`.

## Merge danger

**Door:** two-way
**Blast radius:** retro
