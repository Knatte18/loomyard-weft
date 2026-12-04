# llmkit's self-test records Claude's skip instead of skipping a subtest

`TestClaude/neither_skips/inner` in `internal/testkit/llmkit/llmkit_test.go` skipped on purpose,
to show that `llmkit.Claude` skips when `claude` is not on `PATH`.
The farm's missing-program skip check read that skip as a program the farm lacks and sent the whole run back to the local machine.
A farm trace of a landing verify showed this: the skip of `TestClaude/neither_skips/inner` ("claude is not on PATH") was named as the cause of the fallback.
llmkit is in every full tier2 run, so each such run paid for the farm attempt and then the local run.

The self-test now records the skip and never provokes a real one.

- `llmkit.Claude` takes a `testing.TB` instead of a `*testing.T`.
  Each caller outside llmkit passes the `t` of its own test, which a `*testing.T` satisfies.
  No build of those callers was run here.
- The test wraps the `testing.TB` in a `skipRecorder`, whose `Skipf` stores the formatted reason and ends the goroutine with `runtime.Goexit`, as a real skip does.
  `Claude` runs in a goroutine of its own, so the recorded skip ends that goroutine and not the test.
- `TestClaude` compares the recorded skip reason with the expected one, in place of the old `wantSkipped` flag,
  so the test now also pins the reason text that names the override variable and `claude`.

## Design decisions

The skip check itself is unchanged.
It keeps flagging any real skip for a missing program, such as `claude` in a run that needs it.
Teaching the check to ignore a skip under a passing parent would have made it trust test structure,
and a real missing-program skip nested the same way would then have gone unnoticed.

## To check by hand

A full tier2 run on the farm with llmkit among its targets, to confirm it finishes there with no local re-run.
A build of every package that calls `llmkit.Claude`, to confirm the `testing.TB` signature compiles at each call.
Neither was run here.

## Merge danger

**Door:** two-way
**Blast radius:** llmkit
