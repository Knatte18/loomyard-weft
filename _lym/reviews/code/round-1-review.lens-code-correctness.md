```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens, taking each function, branch and error path the diff changes through concrete inputs.

**List (case run, result)**

`retro.sh`, roots:
- `PROJECTS` set to `a::b:` (empty elements): the empty root matches nothing. Correct.
- `PROJECTS` empty or unset, with no numbered account: the unmatched glob stays literal and `-e` filters it out. Correct. The exit message then prints the raw glob, which is harmless.
- Real default roots over three landed runs: exit 0, 35 main sessions, 25 forks, nothing missing. Correct.

`transcript_files`:
- Missing root, or no transcript at all: empty output, a `missing.jsonl` row and no `set -e` abort. Correct.
- One session under two roots, the older copy shorter: the newer copy is read, once. Correct.
- Forks of one session split over two roots: both are read, after their session (`.` sorts before `/` under `LC_ALL=C`). Correct.
- Equal modification times: the earlier root wins, as in `newestTranscript`. Correct.

Per-run loop and `transcript`:
- Empty transcript file: a row with 0 turns. Correct.
- Unreadable transcript: jq names the file and the script exits 2. Not swallowed. Correct.
- Session with no usage record: `$u` is `{}`, so cost is null. Correct in `sessions.jsonl`; see finding 1 for the sum.

Usage read (`xargs git show | jq`):
- Three real tags: `usage.jsonl` is byte-identical to the output of the old per-record loop. Correct.
- No usage paths: `xargs -r` starts nothing and jq reads empty input. Correct (by reading).
- Records with no final newline: the joined stream parses. Correct.
- Malformed record: jq fails and the script exits 5. The old loop would also abort under `pipefail`. Correct.
- `git show` failure: `xargs` returns 123 and `pipefail` aborts. Correct (by reading).
- Names the pattern could wrongly match: `session-history.json` lives in the hub's scratch directory. None of the 25 newest archive tags holds it. Correct.

Exit check:
- No transcript for any named run, with and without an archive tag: exit 1, `figures.md` written. Correct.
- Some runs without transcripts: exit 0. Correct (by reading, and asserted by the test).

`figures.jq`:
- `median` of an empty list is null, and `money` of null is `unpriced`. Correct.
- `total_cost` with no records gives `-`, with all unpriced gives `unpriced`. With some unpriced it gives `$x + unpriced`. Correct.
- Outliers in an all-unpriced row of three: chosen by turns only, shown as `(2 turns, unpriced)`. Correct.
- `shown_id`: forks keep the whole id and sessions get eight characters. Every caller's row carries `kind`. Correct.

**Findings**

1. LOW, `design`, `tools/retro/figures.jq:30` (`total_cost` over `$usage`).
   - Summary: a run's cost sum shows no `+ unpriced` when a session has a transcript but no usage record, although `sessions.jsonl` gives that session a null (unknown) cost.
   - Case: priced records for s1 to s3 and a transcript-only s4 would print a plain `$2.3`, as if complete.
   - Evidence: `figures.jq:30` sums only `$usage` rows. `retro.sh`'s `transcript` sets `cost: $u.cost` from `{}` when no record matches. In the real run, 35 main sessions had 34 usage records.
   - Limits: the sum already left such sessions out before this diff. What is new is the marker that implies completeness when absent. The unmatched real session appears to be in `tent-out-1-exits`, which already prints `unpriced`, so I saw no wrong real figure.

I found no other correctness defect.

**Tool calls**
1. Read `usagehistory.go` and listed the usage files at 25 real archive tags: context lacked where `session-history.json` is written.
2. Ran the script on real runs, with empty roots and with an empty home: context held no run output.
3. Compared old and new usage reads, and ran the merge, unpriced, malformed and unreadable cases: context held no run output.
4. Removed the throwaway repository: cleanup, not a read.

Throwaway repository created and removed: `.scratch/gitcheck-code-correctness`.
