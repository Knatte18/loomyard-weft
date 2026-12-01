```yaml
lens: fix-consistency
outcome: reported
```

Task: checking that the fix's change set agrees with its surroundings (fix-consistency lens).

1. **LOW.** Changed text: `_lym/landing/summary.md`, the new "What changes" bullet "The package's other offline tests that ran serially and touch no process-wide state now call `t.Parallel` too."
   - **Summary:** its sibling under "Design decisions" was not updated, so "Why these tests can run in parallel" now reads as covering the offline tests too, and it is untrue of them.
   - **Evidence:** that bullet says "Each test copies a hub into its own temp directory. The fixtures find their processes by that test's own worktree, hub path or temp directory, and each hub's tmux server runs on that hub's own socket key. No test in the set changes the environment…". The newly parallel offline tests, such as `TestMustSpawnDriver`, `TestResolveSeedDriver` and `TestResumeParkedDriver`, copy no hub and start no tmux server. The bullet needs to be limited to the tmux-tier tests, or to say why the offline ones are safe.

I found no other disagreement. The remaining serial classes named in the summary match the comments on those tests, and the count of twelve plus the guard matches `547298fb5`. This rests on the parent's earlier reads and diff output.

I made no further tool calls.
