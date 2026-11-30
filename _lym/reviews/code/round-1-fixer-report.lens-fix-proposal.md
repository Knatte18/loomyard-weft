```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer proposals (F1, F2, F4) that the fix carried out.

1. **MEDIUM**: F2's proposal covers only `NoCarry` and copies, so other calls that demand a fresh run can still replay cached results.
   - **Changed text:** `internal/gateslot/pool.go` `TierEnv` (`tier.TestCache && !tier.NoCarry`), its doc comment, and the new "run live" sentences in `internal/gateslot/doc.go` and `internal/gatecli/doc.go`.
   - **Evidence:** `greenRun.reuses` (`internal/gatecli/green.go:340`) refuses a carry on four conditions: `!g.noReuse && !run.tier.NoCarry && !run.tier.Manual && run.number != gateslot.BilledTier`. Its comment says of the last two that "a call that names it wants it run".
   - **Cases:** a manual tier or the billed tier with `test_cache: true`, or any `test_cache` tier under a gate key with `gate.gates.<key>.reuse: false`, gets `-skip=^tierN$`. An unchanged package then replays `(cached)` and no test runs.
   - **Why the key matters:** `template.yaml:26` describes `reuse: false` as keeping the call "from skipping a tier an earlier call already passed over the same clean tree". A replay does that in effect.
   - **Limit:** `noReuse` lives on `greenRun` (`green.go:365`), which is nil on a dirty tree, so the key case would need to be read from the config or request, not from `green`.

2. **MEDIUM**: the F2 wording brings back the defect F1 fixed, a config key named bare in new comments.
   - **Changed text:** the added line "A `carry: false` tier, a --no-carry call and a --copies call ..." in both `internal/gateslot/doc.go` and `internal/gatecli/doc.go`.
   - **Evidence:** `PATTERN.md:17` (`PATTERN-config-key-names`) requires the key in full, here `gate.tiers.<tier>.carry`, as `green.go`'s `reuses` comment already writes it. The review rejected the neighbouring bare `carry: false` lines as justification.
   - **Not affected:** the same phrase in `template.yaml` sits inside the config file itself.

F1's renames and F4's test: no findings.

Tool calls (1 of 6):
- One Bash call: grepped `noReuse`, `TierEnv(` and `reuse: false`, read `green.go:325-345`, and grepped the `PATTERN-config-key-names` entry. My context held neither the carry predicate nor the rule's text.
