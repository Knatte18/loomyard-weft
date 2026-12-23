```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness review of the diff's changes to `retro.sh` and `figures.jq`.

**Functions and branches, with the case run**

`tools/retro/retro.sh`
- **Default roots (39-43), no numbered account:** the unmatched glob stays literal, and `-e` rejects it later. Correct.
- **`PROJECTS` set:** two absolute roots split on the colon and both are searched. An empty element becomes the root `/<name>`, which matches nothing. Correct.
- **`transcript_files`, unmatched globs or a missing root:** every `if` ends 0 and the output is empty, so `set -euo pipefail` does not abort. Correct.
- **`transcript_files`, one session in two roots:** it is listed once. The later mtime wins, and on a tie the first root wins, as in `newestTranscript`. Correct.
- **`transcript_files`, ordering:** in the C locale `.` sorts before `/`, so `s1.jsonl` comes before `s1/subagents/…`. Correct.
- **`transcript_files`, fork under a root without its session:** I ran it. The fork is listed as `fork` and the script exits 0. Correct, since a transcript exists.
- **Read loop (135-139):** no command in the body reads the loop's stdin, and `kind` is set from the relative path. Correct.
- **Malformed transcript:** I ran it. `jq` reports the parse error and the script exits 5 before it writes `figures.md`. The error is not swallowed, and the base also aborted here. Correct.
- **Usage read (102-105), no records:** `xargs -r` starts nothing and `jq` reads nothing. Correct.
- **Usage read, many records:** `git show` of blobs concatenates JSON values, which `jq` reads as a stream, also across `xargs` batches. A real run over three landed runs gave 34 records, each with a matching transcript. Correct.
- **Usage read, failing `git show` or malformed record:** `pipefail` and `set -e` abort the script, as before. Correct by reading; not run.
- **`cost: $u.cost`, no usage record or a null price:** gives null. Correct.
- **Exit test (147-151):** any transcript file yields an `S` row, even an empty one, so an empty `sessions.jsonl` means no transcript. Correct.

`tools/retro/figures.jq`
- **`median`, empty list:** null, and `money` prints `unpriced`. Correct.
- **Outliers, row with every session unpriced:** I ran it. The median cost is `unpriced`, no session is an outlier on cost, and the turn outlier is still found. Correct.
- **Outliers, mixed row:** an unpriced session is listed only on turns (`tent-out-1-exits 1ec6328b (75 turns, unpriced)` in the real run). Correct.
- **`total_cost`:** no records gives `-`, all null gives `unpriced`, and mixed gives `$x + unpriced`. Correct for the records it is handed.
- **`total_cost`, main session with no usage record:** incorrect, see finding 1.
- **`shown_id`:** a main session gets 8 characters and a fork its whole id, in every table that uses it. Correct.

**Findings**

1. **LOW, design, `tools/retro/figures.jq:28`:** the run's cost sums only `$usage`, so a main session with no usage record is dropped without a mark.
   - Its cost is null in `sessions.jsonl`. `figures.jq:5` says a null cost "is shown as unpriced", but the Runs row shows a plain sum that reads as complete.
   - I ran three unpriced sessions with one usage record of $1.5. The row was `| r | 3 | 0 | $1.5 |`, with no `+ unpriced`.
   - The case occurs in real data: the gate-fixer session `9e99173a` of `tent-out-1-exits` has a transcript of 21 turns and no usage record. That run's cell reads `unpriced` only because its usage records also lack prices.
   - The test fixture has the same gap in session `s4`, hidden by the unpriced `s5` (`retro_integration_test.go:210`, `:253`).
   - Fix: also count the run's main sessions that have no usage record as unpriced in that cell.

**Tool calls**
- **Call 1:** ran `retro.sh` over three real landed runs, with output inside the throwaway repository. The context held no run of the changed code on real data.
- **Call 2:** ran `figures.jq` on unpriced rows, and `retro.sh` on an orphan fork and a malformed transcript. The context held no result for these cases.

I created one throwaway repository, `.scratch/gitcheck-code-correctness`, and removed it.
