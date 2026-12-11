Findings, lens fix-code-consistency. Sets rerun: FrictionReflectConfig and TimeoutMin docs, `ErrDecode` sites in `reflect.go`, and the agent and orch doc sites.

**Findings**

1. LOW — `internal/dobbyengine/doc.go:608-617` is stale against the changed behavior.
   - Line 617 says the next start "waits `loom.friction.timeout_min`, doubled per further failure up to a day". `failReflection` now floors that wait at one minute. It also waits the full day when the settings do not load.
   - Lines 608-611 list the conditions for starting a reflection. They omit the new `TimeoutMin < 1` skip, and nothing in the doc records that 0 resolves to the shuttle run timeout.
   - Lines 605-607 and 613-618 do not say that an undecodable record or retry state reads as absent.
   - The package doc is the only place that describes the step's whole behavior, so a reader would notice the gap.
   - Evidence: `reflect.go:205` and `reflect.go:51` carry the new rules, and `doc.go:617` is the one place where the old rule still stands.

**Unchecked sets**
- F5, F6: the only occurrences of "tidy agent" and "describer agent" near `AgentShuttle` and `NearestOrch` in `dobbyengine/*.go` were the two sites the fixer changed.
- F1: the config seam and the harness are the only constructors of `FrictionReflectConfig`.
- F4, `reflect.go:344`: this `UpdateJSON` stays unguarded, which is safe because it follows a fresh write of that same file.
- F1, `internal/beamcli/dobbyagents.go`: not verified that `shuttleengine.LoadConfig` is fed the dobby worktree's `dirs` the way the prime's hub wiring feeds it, which the review itself marked unverified. No beamcli test covers the new zero-timeout branch.
- No other finding has an unchecked set.

Tool calls:
1. Bash grep for `FrictionReflectConfig{`, `FrictionReflectDeps{`, `timeout_min` and the `ErrDecode` and JSON sites. The context lacked the sets of constructors, docs and read sites.
2. Read of `internal/dobbyengine/doc.go` lines 600-630. The context lacked the package doc's reflection section.

No throwaway repositories created.
