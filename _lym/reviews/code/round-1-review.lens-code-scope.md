```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the board entry's goal points (code-scope lens).

**Changes to decisions**

| Change | Traces to |
|---|---|
| `retro.sh`: several transcript roots and `transcript_files`, which merges sessions and keeps the newest copy | G1, read every account's root and merge |
| `retro.sh`: `PROJECTS` takes a colon-separated list | Forced by G1, since the override must be able to name several roots |
| `retro.sh`: missing text "transcript directory" becomes "transcript", header comments | Forced by G1 |
| `retro.sh`: exit 1 and stderr message when `sessions.jsonl` is empty | G2, exit nonzero |
| `retro.sh` and `figures.jq`: null cost, `median`, `money`, outlier test | G3, unpriced sessions left out |
| `figures.jq`: `total_cost` in the Runs table (`unpriced`, `+ unpriced`, `-`) | Forced by G3, since null costs now reach that sum |
| `figures.jq`: `shown_id` prints a fork's whole id | G4, tell forks apart |
| Stencil: transcript path sentence | G5, correct the path |
| Stencil: "the session as `figures.md` names it" | Forced by G4 |
| Test: two accounts, an older copy, an unpriced record, the exit 1 case | Forced by G1 to G3 |
| `docs/research/README.md` and the report's `outcome` | Forced by `PATTERN-research-preamble` |
| Commit 5edcdbc6b: one `xargs git show` for all usage records | No goal point. Forced by the G3 test fixture (see below) |

**Decisions to changes**

| Decision | Built by |
|---|---|
| G1, root of every account the hub lists, merged | The roots list and `transcript_files`; the source of the list differs (finding 1) |
| G2, exit nonzero when no named run has a transcript | The final check |
| G3, unpriced session out of medians and outliers | `retro.sh` and `figures.jq`, using the entry's first alternative |
| G4, enough of a fork's id | `shown_id` |
| G5, stencil path | The stencil edit |
| G6, leave `tools/forkaudit` alone | Respected: the diff does not touch it |
| `Added after Discussion` entries | None exist |

**Commit 5edcdbc6b is not a finding.** The first verify run halted because `tools/retro` started 17 processes, past the 16.8 its cost baseline allows (`_lym/loom/friction/loom-halt.md`). The old loop started one git process per usage record, and the test fixture gained a record. Batching the reads is the edit that removes that rise. The commit message gives only the per-record process cost as its reason, not the test budget.

**Findings**

1. **LOW, `scope`**, `tools/retro/retro.sh`, the default `roots` list (`"$HOME"/.claude-account[0-9]*/projects`).
   - **Summary:** G1 asks for the root of every account the hub lists and points to `tools/tokencount`. The script globs directory names under the home directory instead.
   - **Gap:** `tokencount` locates sessions through `knownConfigDirs`. That also covers the retired account list's directories, the directories recorded in kept run directories' `account.json`, and the env module's `CLAUDE_CONFIG_DIR`. A session recorded under one of those outside the `~/.claude-account&lt;n&gt;` form is missed unless `PROJECTS` names it.
   - **Why LOW:** every registered account's directory is `~/.claude-account&lt;n&gt;` by construction, so the glob covers the registered accounts. `summary.md` states the choice, but only names the harmless direction (an unregistered account being included).
   - **Fix:** state in the script header and `summary.md` that a config directory outside that form needs `PROJECTS`, or take the roots from the engine's own list.
   - **Evidence:** `internal/shuttleengine/claudeengine/transcriptread.go:35-118`; `accountconfig.go`, `numberedConfigDir`; `_lym/discussion/decision-record.md:16-17`; `_lym/landing/summary.md`, "Design decisions".

No unrequested change and no unbuilt decision otherwise.

**Tool calls**
1. `git log` with trailers, and a search of `_lym` for a reason behind the second commit: my context held no recorded reason or trailer check.
2. Read `_lym/loom/friction/loom-halt.md`: call 1 named it as the likely reason, and it was not in the manifest.

I created no throwaway repository.
