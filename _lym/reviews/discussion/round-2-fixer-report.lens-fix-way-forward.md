```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that each way forward the round-2 fix added can be carried out and leads somewhere useful.

**MEDIUM: D6's new toolchain-mismatch fallback has no way forward, and the listener does not re-resolve on its own.**
- Changed text: D6, "For every language, an attempt whose worktree toolchain is none of those falls back to this machine before it sends the run, naming the worktree's version and the provisioned one." Also "A worktree whose `.venv` was made from another CPython patch or uv version than the anchor's so runs on this machine."
- Problem: the fallback names two versions and no next step, and the step a reader would guess does not help. Rebuilding the anchor's `.venv` with the worktree's CPython leaves every run local. The listener resolves the toolchain once, at start (`internal/gatecli/farm.go:139-144`). Its drain check, `listenerDrainCause(binary.Replaced(), latest, cfg.Farm.Listen, boundDigest, latestDigest)` at `farm.go:137`, reads only the binary, the config and the token, never the anchor's toolchain. So after a CPython or uv upgrade across the hub, the anchor's included, every python tier run stays on this machine until someone restarts the listener, and nothing says so.
- A related case: when the anchor holds no `.venv`, the listener provisions `farmwire.Toolchain{Language: language}` with an empty version (`farm.go:143`). The fallback then names an empty provisioned version.
- Evidence: `farm.go:130-144` as quoted in context.
- Needed: the fallback line should name the way forward. Either remake the worktree's `.venv` from the anchor's toolchain, or rebuild the anchor's `.venv` and restart the farm listener. Alternatively, D6 should make the listener drain when the anchor's resolved toolchain changes. The empty-version case should name the missing anchor `.venv` (D8).

**LOW: the narrowed Open risk hands the CPython-relocation fact to "the parent" without a step the parent can take.**
- Changed text: Open risks, "Observing it needs a Python run, which the session writing this record refuses, so the parent settles it."
- Problem: the parent cannot run Python either unless `shuttle.deny_python` is lifted. The tier1 farm acceptance row would already observe the fact, since it runs a provisioned CPython from the farm's toolchain directory. As written, the risk names no action that settles it.
- Evidence: the system prompt, "say so to the operator or your parent, who can set shuttle.deny_python: false for the hub"; the decision record's tier1 farm acceptance row.
- Needed: name the step, either the operator lifting `shuttle.deny_python` for one observation, or accepting the tier1 farm test as the observation.

**LOW: D4's per-tier JUnit file assumes one invocation per tier.**
- Changed text: D4, "Red-first gives the gate's `--junit-xml` a file of its own per tier … and the gate leaves that file in place."
- Problem: a tier with more than one invocation, for example one per `dir`, would write the same file each time. The new `farmBar` rule guards this case on the farm but not for red-first's local run. Red-first's judge would then read only the last invocation's results.
- Evidence: F16's own premise, "a pytest tier with several invocations would write one path over and over" (review, F16), which the fix addressed only in `farmBar`.
- Needed: one file per invocation, or a statement that red-first's python tier runs one invocation.

No tool calls made; no throwaway repositories created.
