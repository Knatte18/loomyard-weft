```yaml
lens: fix-proposal
outcome: reported
```

Task: fix-proposal check of the review's proposals as the fixer carried them out (F1–F7).

No findings. I made no tool calls and created no throwaway repositories.

The cases I tried against the proposals, all from inherited context:

- **F1:** if both tiers fall back to this machine, the local build still prints the marker once, but the tier9 log assertion for the farm reuse fails, so the test cannot pass that way.
- **F4:** the run's processes have ended before `keepBuild`, so the `Lstat` check does not race with the run user.
- **F5:** `run/tree` exists before `layOut`, so `emptyDir` fails only on a real removal failure. The run then ends with no result, which the caller already handles.
- **F2, F3, F6, F7:** I built no case where the proposed change is wrong or breaks something elsewhere.

Outside my lens: in `docs/gate-farm.md`, the new "A `shared_build` tier's run goes to the farm too." follows a sentence saying a vstest tier "stays on the hub's machine too", so the second "too" reads oddly.
