```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change, I listed what reads or describes it and whether the diff leaves any of that wrong.

**What each change touches**

- **`refuseCaller` signature** (gains a `sandbox` callback; own-hub reach split into `refuseOutsideOwnReach`):
  - Its only caller is `refuseCallerIn` (`internal/tendercli/cli.go:142`). No test calls `refuseCaller` directly; the grep in my context shows no such call. Covered.
- **`refuseCallerIn`** (fills the sandbox check with `sandboxhub.RunMayWrite`):
  - All three call sites go through it: pause at `cli.go:235`, resume at `cli.go:342`, revive at `cli.go:417`. Reap uses `refuseReapCaller` and is unchanged, as intended.
  - `lym p` and `lym r` are documented as shortcuts for the first two verbs (`doc.go:5`, `cli.go:163`). Covered.
- **New refusal message** (sandbox check could not be settled):
  - No test or doc quotes it.
  - The existing refusal strings that tests assert ("ask your parent session") are unchanged, and the new message keeps the same way forward. Covered.
- **Caller-rule behaviour** (a run session of an owning hub may act on any pair or the whole hub):
  - `internal/tendercli/doc.go:15-23` is updated.
  - `docs/overview.md:1189-1191` and `:1244-1246` are updated.
  - Covered, no changes needed:
    - `internal/tenderengine/doc.go` states no caller rule.
    - `docs/skills.md:170` only maps a skill to a verb.
    - The verbs' cobra `Long` help states no caller rule.
- **Sandbox permit description** (`sandboxhub` package doc, `creelconfig` doc and template comment):
  - Updated in `internal/sandboxhub/sandboxhub.go:1-3`, `internal/creelconfig/doc.go:16-19` and `internal/creelconfig/template.yaml:5`.
  - `internal/creelconfig/config.go:30,45` describes only what the key lists. Covered.
  - `internal/configcli/doc.go:43`, `configcli/hubwide.go:70` and `boardcli/doc.go:57` each describe the permit only for their own write. Covered.
  - The steps-outside-a-run texts are not stale:
    - Files: `boardengine/outsidesteps.go:1-4,67,88-92`, `boardengine/doc.go:584-586`, `boardcli/doc.go:58-60`, and the test strings in `outsidesteps_test.go:119,190`.
    - They name exceptions only for the refused steps that the warning detects: cloning, hub-wide config, task creation.
    - Pause, resume and revive are not among those steps, so leaving them out is correct.
- **Test file header** (`cli_test.go:1-4`): updated for the new fixture. Covered.
- **Repository rules**:
  - No `PATTERN.md` entry or `pattern/` background file describes the sandbox permit or the tender caller rules; my grep for "sandbox" in `PATTERN.md` and `pattern/` turned up no such entry. Nothing to update.
  - `PATTERN-config-key-names` is met: the docs name `creel.sandbox_hubs` in full.
- **Declared PATTERN changes**: the directive declares none. Nothing to check.
- **Commit messages and departures**: the two commits carry no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed. The goal is a feature, and no test from the review base was loosened.

**Findings**

None from this lens.

**Tool calls**

1. Grepped for files naming `tender pause/resume/revive` and the phrase "own pair" across `internal/`, `docs/` and `pattern/`. My context lacked every doc and stencil describing the tender caller rules.
2. Grepped `docs/skills.md`, the stencil and plugin directories, `PATTERN.md` and `pattern/` for tender and sandbox. My context lacked whether any stencil or rule document describes the permit.
3. Grepped `tenderengine`, `creelengine` and `orchengine` `doc.go` for caller-rule wording. My context lacked whether the engine docs restate the rule.

I created no throwaway repositories.
