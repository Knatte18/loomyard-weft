# Gate fix reply

## Fixed

- `internal/shuttleengine/run_test.go`, both line-length findings on `gatedRunWithNotice`:
  the over-long doc comment line is rewritten as a shorter sentence,
  and the over-long inline comment is split into two sentences.
  Only comments changed. Commit `fa81c773a`.

`lym gate test --gate darn-write` exited 0 on the fixed tree before the commit: tier1 and the guard tier0 run reported no failures.

## Left

None.
