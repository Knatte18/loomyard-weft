---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/areaengine/session.go#SessionPlaces.Bolt
    summary: The SessionPlaces.Bolt doc comment, which the F7 ruling names, never says stencils, and the change description wrongly claims it already met F7.
    fix: "In internal/areaengine/session.go, replace the two comment lines above the Bolt field of SessionPlaces with: `// Bolt is the hub's Bolt checkout: the board, the specs, the stencils, the hub's config and its machine-local state.` and `// It is granted whole with write, so a narrowed session can still rewrite the config, stencils, specs and board that hub-wide sessions read from it.` Then, in _lym/landing/summary.md, rewrite the third bullet to say that the overview and the package doc already stated the Bolt grant, and that the SessionPlaces.Bolt doc comment now names the config, stencils, specs and board too."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/areacli/session.go#hubWideRoles
    summary: The hubWideRoles doc comment still gives the prime's old reason, no task pair to narrow to, which the diff replaced in NarrowsToPair, the areaengine package doc and the overview.
    fix: "In internal/areacli/session.go, replace the hubWideRoles doc comment line `// A session of the prime keeps the hub's domain too, since it has no task pair to narrow to.` with `// A session of the prime keeps the hub's domain too, since its verbs create, start, land and remove the hub's task worktrees and act across them.`"
---

### [MEDIUM] F7's Bolt doc comment is left short of the ruling

**Location:** `internal/areaengine/session.go:62-63`, the doc comment on the `Bolt` field of `SessionPlaces`.

**Issue:** The board entry's F7 ruling asks for two places to say that a narrowed session can still rewrite the config, stencils, specs and board that hub-wide sessions read from the Bolt checkout: `SessionPlaces.Bolt`'s doc comment and `docs/overview.md`.
The overview already said so at line 1100, and the diff does not touch it, which is correct.
The field's comment lists "the board, the specs, the hub's config and its machine-local state" and says a narrowed session "can rewrite what hub-wide sessions load from it".
It never names stencils, so it does not carry the list the ruling asks for.
`_lym/landing/summary.md` lines 14–16 say this comment "already said" so and was left unchanged.
That claim is not borne out.

### [LOW] areacli's hubWideRoles comment keeps the replaced prime reason

**Location:** `internal/areacli/session.go:97`.

**Issue:** The diff replaces the prime's reason, "since it has no task pair to narrow to", with the reason its verbs act across the hub's task worktrees.
It does so in `NarrowsToPair`, the areaengine package doc and the overview.
The `hubWideRoles` comment in areacli states the same rule with the old reason.
The change description itself calls that reason a description of the case rather than a justification.
The old sentence is not false, so the severity is LOW.

## Rejected

- The F5 wording "or by a binary without the session verb" where the ruling says "or before this change landed": no finding. The change that ruling means is the one that added the session verb, so the two say the same thing, and the diff's wording does not go stale when later changes land.
- The doc.go and overview's "So does" and "So do" sentences after the new F6 reason: no contradiction. Both still read as "keeps the hub's domain" for the hub-wide roles, and the roles they list are unchanged.
- The code-affected-set lens's severity MEDIUM for F2 was lowered to LOW, because the stale sentence is still true and only gives the weaker reason.
- The change description's Merge danger lines: `two-way` and `docs` each hold one value and fit a diff that touches only comments and prose.
- Names of the tooling: the new comment, overview text and commit messages name no task, run, finding number or tooling.
- The scope focus entry: the diff changes no code body and states no follow-up as done or planned.
