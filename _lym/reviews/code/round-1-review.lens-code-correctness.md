```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the changed Go code in `internal/rewriteengine` and `internal/rewritecli`.

**List: function or branch, case run, result**

`MeasuredRate`:
- nil slice: `DefaultRate`, 0. Correct.
- Another round, model or effort: skipped. Correct.
- `Bytes == 0`, from a plan written before the field existed: skipped, so no division by zero. Correct.
- Peak of exactly 40,000: skipped, since exactly half is the start cost. Correct. 40,001 counts.
- Peak below `StartTokens`: skipped, so the rate is never negative. The trial worktree has a real case: 15,165 bytes with a peak of 16,881.
- Several blocks: the highest rate and the count of blocks used. Correct.

`ReadMeasurements`:
- File or directory absent: zero record, nil error, so the default rate. Correct.
- Malformed file: the error is returned, not swallowed. See C2.

`StorePeak`:
- First store: `UpdateJSON` creates the file. Correct.
- Same block and plan again: `Planned.Equal` survives the JSON round trip, so the entry is replaced, not duplicated. Correct.
- Same block name in a later plan: a second entry is kept. Correct.
- Two leads checking at once: one exclusive lock covers the read and the write. Correct.
- Write failure: the old file stays, because the write is atomic. Correct for the record; see C2 for the caller.

`Divide`, `Block.Bytes`:
- Sums `file.Size` per block, and a new block starts at zero. Correct.
- One file above the target: gets a block of its own with its own bytes. Correct.

`check`:
- `Check` returns an error: passed on, nothing stored. Correct.
- The block fails: nothing stored, and the verdict is returned with a nil error. Correct.
- It passes with a peak of zero: nothing stored. Correct.
- Two workers on one block: `findWorker` takes the last started, and its peak replaces the earlier one. Correct.
- The second worker fails after the first passed: the first worker's peak stays, and it is still a valid measurement of a passing worker. Correct.
- The round was divided again: the old block is no longer reachable, and a same-named new block finds no worker started after the new plan. Nothing is misattributed. Correct.
- `StorePeak` fails: see C2.

`divide`:
- Rate 0: the measured or default rate, with its origin. Correct.
- `--rate 2`: used as given, origin `--rate`, measurements not read. Correct.
- `--rate -1`: refused. Correct.
- `--rate NaN` or `+Inf`: see C1.
- `WritePlan` fails: now returns no plan with the error. Correct.
- No files selected: error, and the old plan is untouched. Correct.

`measuredRate` in `cli.go`:
- Zero blocks and several blocks: rate and text agree. Correct.
- Read error: passed on. Correct.

**Findings**

C1. NIT, design, `internal/rewritecli/cli.go:161`
- Summary: `--rate NaN` or `--rate +Inf` passes the check, and `divide` then stores a plan, prints an empty line and exits 0.
- Evidence:
  - `internal/rewritecli/cli.go:161` tests only `rate < 0`, which is false for both values.
  - `cli.go:168-171` now puts the rate in the output map.
  - `internal/output/output.go:19` drops the `json.Marshal` error, and JSON cannot encode either value.
- The base accepted these values too, but still printed an envelope. The lost envelope is new.
- Fix: also refuse a rate that `math.IsNaN` or `math.IsInf` reports, in the same condition. I derived this from the code and did not run it.

C2. LOW, design, `internal/rewritecli/cli.go:338`
- Summary: when storing the peak fails, a block that passed is reported as an error without its verdict or peak.
- Evidence:
  - `cli.go:338` returns the verdict beside `StorePeak`'s error.
  - The command's `RunE` handles `err != nil` first and prints only `"rewrite: "+err.Error()`.
  - `internal/state/state.go`'s decode error names no file path.
- Effect: a malformed `measurements.json` fails every later check of a passing block, and every `divide` without `--rate`. Neither message says which file to remove. Atomic writes make this unlikely, hence LOW.
- Fix: wrap the errors of `ReadMeasurements` and `StorePeak` in `internal/rewriteengine/rate.go` with the measurements file's path, and have the store error say that the block itself passed.

**Tool calls**
1. Help of the installed `lym rewrite check`, and the trial worktree's stored plan: a real block to test the small-block cutoff on, which my context lacked. The installed build only prints and stores nothing.
2. `internal/output/output.go`: how `Ok` treats a value JSON cannot encode, one hop beyond the manifest.
3. The installed `lym rewrite check short-001` in the trial worktree, and its files' sizes: a real peak and byte count, which my context lacked.

I created no throwaway repository.
