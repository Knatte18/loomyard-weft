```yaml
lens: fix-consistency
outcome: reported
```

Task: consistency check of the fix's change set against its surroundings.

1. **MEDIUM** — `docs/research/dotnet-clr-crash-cause.md`, `Result in short`, "Strongest candidate" bullet.
   - Summary: the candidate was weakened in `The candidate cause`, but its twin here was left as it was.
   - Evidence: the bullet still says "The resulting burst of concurrent exceptions sometimes trips a runtime fault in .NET 10.0.15."
   - The rewritten section says "The candidate is a fault in .NET 10.0.15 that the check's concurrent work, its failing lookups above all, sets off", and "The other two reports show no lookup."
   - The bullet two above it says "the reports do not show which code faulted."

2. **MEDIUM** — same file, `The change it would take`, the before figure and its closing sentence.
   - Summary: the stated way to recount after the change does not produce the figure now defined.
   - Evidence: the figure is "23 crashes against 160 ... runs of the farm .NET packages test", counted per failing repeat and leaving out the umask test.
   - The unchanged next lines say "the count has to come from the logs (`grep -l 0x80131506`)".
   - `grep -l` lists files. The 20:10 and 20:17 logs hold two and three crashes in one file each.
   - It also lists the umask and Neve crashes, and the 16:30 stand-in log.

3. **LOW** — same file, `Reproduction`, last sentence.
   - Summary: "so the crash does not need other tests running beside it" claims more than the cited logs show.
   - Evidence: the 20:10 and 20:17 logs show that their own tier call ran only the packages test. They do not show that no other gate run was active on Neve then.
   - The study also says "Neither the logs nor the run records hold ... the machine load at the time of a crash."

No further tool calls, and no throwaway repositories.
