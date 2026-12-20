```yaml
lens: code-correctness
outcome: reported
```

I reviewed the code-correctness lens: for each function and branch the diff adds or changes, I traced one concrete case through it.

**Per function or branch: the case I ran, and whether it is correct**

- **`auditReport`, exit 0 path:** a run whose stdout is the `--out` path returns the report text. Correct.
- **`auditReport`, failure paths:** a non-zero exit calls `Fatalf` with stderr. A stdout that differs from `--out` calls `Errorf` and the read goes on. A failed `ReadFile` calls `Fatalf`. Correct. This is what each former row did inline. In `TestForkauditPlanSection` a stdout mismatch used to call `Fatalf` and now calls `Errorf`, which reports the same failure.
- **`TestForkauditReport`, step 1 (`--runs ghost`):** the work directory is absent, so the script creates and marks it. The report has the no-forks sentence and names ghost as unmatched. Correct.
- **Step 2 (marked work directory with a stale intermediate):** the work directory is already marked by step 1 and still holds step 1's intermediates. `markedDir` rewrites the marker, the test writes `candidates.txt` and `keep.txt`, and `--since 2026-10-14` runs over an empty projects directory. The script deletes its own intermediates (`WORK_FILES`) and leaves `keep.txt` alone (`forkaudit.sh:238-240`). The no-forks and no-unmatched checks hold. Correct.
- **Step 3 (full run):** transcripts are placed here, after the two no-forks steps, so those steps still see an empty projects directory. `fullArgs` fixes one absent records path, so the `- Records:` header line matches between runs. `fullReport` is saved at the end of the check. If the check fails, `t.Run` returns false and the test stops before step 4. Correct.
- **Step 4 (identical second run):** prepare writes `replace me` over step 3's report, then the step runs with the same `fullArgs`. If the script did not replace the file, `auditReport` would read `replace me` and the comparison would fail. So this still checks both that the report is replaced and that the second report matches the first. Correct.
- **Steps 5 and 6 (`--runs alpha`, `--until`):** the work directory and the `--out` file left by earlier steps do not reach the report. `runForkaudit` adds its own absent `--records` path. Correct.
- **Step loop:** with per-iteration loop variables (Go 1.22+), each closure gets its own `step`. `&d` is the outer `d`. A failed step stops the loop. Correct.
- **`recordsRepo`, fast-import stream:** the main commit is `commit refs/heads/main`, `mark :1`, the committer line and `data 7 initial`, with no file changes, so its tree is empty like the old `--allow-empty` commit. Each run's commit has `from :1` as its only parent and its tree holds only `state.json` plus its plan cards, the same as the old `checkout -b <branch> main` plus `add` of those paths. Each data length is a Go `len`, which counts bytes. Inline paths need no quoting.
- **`recordsRepo`, refs per kind:** local gives `refs/heads/<run><suffix>`, origin gives `refs/remotes/origin/<run><suffix>`, and archive gives the lightweight tag `refs/tags/archive/<run>/final`. Each matches the glob that `set_run_ref_globs` builds (`forkaudit.sh:320-322`).
- **`recordsRepo`, details:** fixed committer timestamps do not matter. Every run name appears once and gets one commit, so `log -1` and the `-S` search each see one commit per run (`TestForkauditPlanSection`'s runs are alpha and alpha-two, with no duplicates). Random map order of the plan cards changes only the order of the M lines, not the tree. An unknown kind calls `Fatalf`, and a failed fast-import calls `Fatalf` with git's output. Correct.
- **`TestForkauditTraceCrossCheck`, shared build:** all 25 run names are unique, so each fork gets its own project directory, trace file and records refs. Batch resolution searches only the fork's own run refs, so forks that share a fixture start or spawn second cannot resolve to another run's batch. Correct.
- **Per-arm cross-checked totals:** I worked these out from `report.jq:108-111`, where a fork counts once its check is set:
  - raf: ra, alpha, beta, rn = 4 (rl and rp are not counted)
  - file: rb, rd, re, rj, rm = 5 (rk, ro and rr are not counted)
  - none: rc = 1 (rq is not counted)
  - card: rt, ru, rv = 3 (rw and rx are not counted)
  - trace:perhand: rf = 1
  - unknown: rg, rh, ri = 3

  These equal the test's literals. Counting rr, rk or ro would make file 6, so the old "file 0" check still fails on that break. Correct.
- **Narrowed `wantNotReport` strings:** `- agent-rt (rt): card-pack calls` and `- agent-rw (rw): card-pack calls` follow the disagreement line format in `report.jq:116`. rt counts 2 calls and traces 2, and rw has no trace row, so neither line appears and the checks pass. Correct.
- **`wantReport` for the rv row:** `Card pack disagreements:` and `- agent-rv (rv): card-pack calls 2, traced 0` hold, and no other card fork adds a disagreement line. The `Unrecognized trace values: a|b, raf, unknown.` line comes only from rg, rh and ri. Correct.
- **Second run (`--runs rb`, absent records):** `records_found=0`, so `batches.tsv` and `traces.tsv` are empty and rb's batch, trace and cross-check cells show `-`. The header prints `- No cross-check: records repo <dir> not found.` (`forkaudit.sh:461`). rb was cross-checked in the first run, so this ties the dashes to the missing repository. The old row used a fork with no records refs at all. Correct.
- **Failure paths in the shared test:** if `rowWhere` fails on the samples table, `Fatalf` ends the test before the per-row subtests and the second run. That only cuts diagnostics; nothing is left inconsistent. Correct.

**Findings**

None.

**Tool calls**
1. Read `TestForkauditPlanSection`'s records runs and grepped `internal/gitkit/hermetic.go` for a date setting. My context lacked the plan test's run list, which I needed to judge whether the fixed fast-import timestamps make `log -1` ambiguous.

I created no throwaway repository.
