# One tent policy for every language: per-hub agent cache, row tent settings, home toolchains and the tenter release after v0.13.0

`tent-policy-agent-cache` · Task · feature, shuttle, cwd, gate, codex, docs

Decision record: [Sketch](decision-tent-policy-agent-cache.md)

Depends on: [`tent-session-bytes-overrun`](design-tent-session-bytes-overrun.md), [`farmlive-release-only`](design-farmlive-release-only.md)

Filed from the Sketch `tent-grants-by-c0d30c-decisions`.

Takes: tenter's release after v0.13.0 carrying D1's fixture changes (the ${agent_cache} placeholder and grant, the removed agent Go cache grants, GOCACHE and GOMODCACHE out of env.set, the toolchain exec grants, the etc except list, the removed git grants, required: true) and D11's size key with 8 GiB on /tmp and 1 GiB on the home; lym at tenter v0.13.0 as tenter-bump-v0-12-0 lands it; per the record's added decision on one landing change, the plan names that release once tenter has cut it, and the run does not start before it exists: that release is tenter's v0.14.0, which the tenter hub's task ten:release-v0-14-0 tags, and the orch adds that cross-hub edge with lym board set-deps after filing.
Delivers: every step of D1 to D13 in one landing change: go.mod at the new release with its fixture copied into internal/tenting/agentpolicy/grants.yaml (D1, D3, D7, D8, D9 budgets unchanged, D10, D11); the per-hub agent cache path in internal/lymdirs, ${agent_cache} filled and created by forAgent and by createGoCachesAhead from the row's {agent_cache} values, with the no-follow-links check beneath ~/.cache/lym-agent/ and its refusal (D4); Codex's readyHome adding the per-hub cache root only while tenting is on and the folder exists, and template.yaml dropping the go-build and go-mod roots (D4); a tent block per language row in internal/langtable/languages.yaml set through Confinement.Env for session starts, host-started code runs (hubgeom, shuttleengine.CodeRunConfinement) and nested starts, with tent names dropped from the LineWithEnv env list and from gatecli's confinedEnv (D2, D5); the resolved PATH for code runs and launches, the revival line unchanged, and the npmrc read probe (D6); refusedStart's two layer lines (D10); the old-copy refusal and the sentinel that codeRunConfinement, reviveLine and checkTenterStart mark with RefusalOperatorApproval (D13); docs/overview.md, docs/tenter-network.md, docs/languages.md, the study's preamble and its README index entry (D12).
Exports: a per-hub agent cache path function in internal/lymdirs, called by internal/tenting's start resolution, by createGoCachesAhead in internal/shuttleengine/tenter.go and by readyHome in internal/shuttleengine/codexengine; the language row's tent block in internal/langtable, read by internal/hubgeom, internal/shuttleengine and internal/gatecli; a sentinel of internal/tenting for operator-approval refusals, matched in codeRunConfinement, reviveLine and checkTenterStart; a PATH resolver called by codeRunPath and sessionPath in internal/shuttleengine/tentaccount.go; every caller lands in this part.

The part changes these packages:

- internal/tenting (about 450 changed lines)
- internal/tenting/agentpolicy (about 80 changed lines)
- internal/langtable (about 170 changed lines)
- internal/lymdirs (about 30 changed lines)
- internal/hubgeom (about 60 changed lines)
- internal/shuttleengine (about 320 changed lines)
- internal/shuttleengine/codexengine (about 40 changed lines)
- internal/gatecli (about 45 changed lines)
- docs (about 40 changed lines)
- docs/research (about 12 changed lines)
- . (about 4 changed lines)


## Added by the orch (2026-12-19)

The release to take is tenter v0.16.0, tag on c256f7e: it carries D1 and D11 fixture changes and session_bytes 1048576 in the lym-agent fixture.
Copy that fixture whole, budget included; this replaces D9's budgets unchanged for session_bytes.
`tent-session-bytes-overrun` lands docs only and leaves the budget to this task.
