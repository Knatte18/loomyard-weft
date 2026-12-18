```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed output, message or behaviour I found what reads, asserts or describes it, and checked whether the diff leaves any of it wrong.

**Per change, the set found and whether it is covered:**

1. **Probe write-line identity (`writeprobe.go` `walk`/`beneath`/main loop: every write line now carries a `dev:ino`, the walk runs beneath writable directories).**
   - `writableOf` (`tenting.go:844`) consumes the lines and handles the new output unchanged. Covered.
   - `probe_test.go`:
     - `TestConfinement_CheckProbesWrites` runs outside tenter, where host and start identities match, so its counts are unchanged.
     - `TestConfinement_CheckStartsNoProcessPerReadOnlyEntry` (`probe_test.go:172`) counts chmod/ls beneath read-only entries. In that case `found` stays empty and no `stat` runs, so its pin still holds.
     - Covered.
   - `agentpolicy_hub_linux_test.go` adds `shimRoot`. Covered.
   - No test feeds `writableOf` a literal `-` line (grep in `internal/tenting/*_test.go`). Nothing is left asserting the old `-` form. Covered.
   - Rule docs: no `pattern/` file, `PATTERN.md` or `contracts` doc describes the probe's identity output (grep for "write probe", "writableOf", "private home"). Covered.

2. **The `Check` and `writableOf` doc comments (`tenting.go`).** These are the diff's own lines, and no other doc restates their contract (same grep). Covered.

3. **The git-write refusal text (`tenter.go:228`) and `doc.go:99-101`.**
   - No test in `internal/shuttleengine/*_test.go` asserts this message. The only "lets a start write" assertion is `accountlinks_linux_test.go:111`, which matches the other refusal ("write or redirect") and is untouched. Covered.
   - `lym selfreport create` exists (`internal/selfreportcli/cli.go:4`). It refuses inside a tent and says the operator files it from a host shell (`cli.go:45-47`), which matches "from a host shell" in the new text. Covered.
   - `PATTERN-refusal-way-forward` binds only webster/shed/loom, so the shuttle message falls outside it. The way-forward clause still sits at the end. Covered.
   - `pattern/PATTERN-tent-git-writes.md:136-138` says the refusal "names the shipped agent policy's copy over the start's grants file and `lym tenter approve` as the way forward". It still does; the added report clause does not contradict that. Covered.
   - `checkStart`'s own doc (`tenter.go:190`): "A guard's git write the tent could write names the shipped agent policy and its approval as the way forward." It omits the new report clause that `doc.go` now carries. Not covered (NIT, below).
   - `OutdatedAgentPolicyWayForward`'s doc (`tenting.go:676`): "returns the way forward of a start under c whose policy is older than the shipped one." The git-write caller no longer claims "older". Partly stale (NIT, below).
   - `docs/research/trial-step3-rerun-cs-sbone.md:51` quotes the old message as an observed record of 2026-12-18. A historical quote stays correct. Covered.

4. **`docs/research` outcome lines.**
   - `PATTERN-research-preamble` requires a change that acts on a study to update both its preamble and its index entry. The diff updates both (`trial-step3-rerun-cs-sbone.md` preamble `outcome`, `README.md:413`), and their wording agrees. Covered.
   - Whether the "counts no write that lands in tenter's private home" claim is measured is outside this lens.

5. **Commit messages and departures.** The single commit `e62c67c74` carries `Root-Cause:` and no `Pattern-Departure:` or `Loosened-Check:` trailer. Nothing to judge under those bullets.

6. **Declared PATTERN changes.** The directive declares none, so nothing is owed.

**Findings:**

- **NIT · consistency · `internal/tenting/tenting.go:676`**
  - `OutdatedAgentPolicyWayForward`'s doc still frames its use as "a start under c whose policy is older than the shipped one".
  - The git-write refusal (`internal/shuttleengine/tenter.go:228`) now calls it for a policy that "differs" from the shipped one, including the case where the approved policy is the shipped one.
  - The other callers (`tenting.go:365`, `tenting.go:392`) are genuinely about outdated policies, so only the caller-side framing drifted.
  - Evidence: `tenting.go:676`, `tenter.go:228`.

- **NIT · consistency · `internal/shuttleengine/tenter.go:190`**
  - `checkStart`'s doc says the git-write refusal "names the shipped agent policy and its approval as the way forward".
  - It does not mention the report through `lym selfreport create` that the message and `doc.go:99-101` now name.
  - Evidence: `tenter.go:190`, `tenter.go:228`, `doc.go:99-101`.

I created no throwaway repositories.

Tool calls:
1. Grepped `internal` and `cmd` for the refusal text, `OutdatedAgentPolicyWayForward` and `selfreport create`; grepped the tenting tests for `-` write lines; grepped docs for probe mentions. My context lacked the callers and assertions of the changed message and output.
2. Grepped the shuttleengine tests for "lets a start write" and the tenting tests for identity cases. I needed which tests assert the changed refusal and the probe identity.
3. Grepped `probe_test.go` test names and comments, and the shuttleengine tests for git-write refusals. I needed what the probe tests pin and whether any match the old text.
4. Grepped `pattern/`, `PATTERN.md`, `contracts` and `docs` for rule docs describing the probe or refusal. My context lacked the rule documents describing the changed behaviour.
5. Read `pattern/PATTERN-tent-git-writes.md:125-150`. I needed its start-check rule, which states the refusal's way forward.
