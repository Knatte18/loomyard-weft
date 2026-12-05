```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced what the session-narrowing change forces outside its own lines.

**What each change reaches, and whether it's covered**

- **`VerbRules` added to `servedVerbs`** (`protocol.go:41-49`). It reaches the refusal list in `protocol.go:190-192`, which picks up the new verb by itself, plus the supervisor's `handle` switch, `areaengine/doc.go` and the overview's verb list. All covered.
- **`askFromInside` now calls `callFromInside`** (`hostexits.go`). Its callers (`OpenWindowFromInside`, `HibernateFromInside`, `RecordDeployFromInside`) and `hostexits_test` see the same result as before. Covered.
- **`Restrict` split into `restrictLandlock` + `installFilter`, and `Narrow` added.** `Restrict` callers keep the same order; `restrict_other.go` gets `Narrow`. Covered.
- **The new hidden verb `session`.** It is added to `cli.go` `AddCommand`, the `areacli/doc.go` verb paragraph and both overview lists. `cli_test.go` asserts nothing about hidden verbs. Covered.
- **The `PATTERN-closed-area` entry.** `PATTERN.md` carries the new text, matching the rendered constraint. No `pattern/` background exists for it. Covered.
- **The study preamble and its index entry** (`PATTERN-research-preamble`). Both outcomes are updated and agree, and the status stays `open`. Covered.
- **Provider lines wrapped inside an area** (`inAreaSession` in `run.go`, `relaunch.go`, `accountrelaunch.go`, `open.go`). Reed stores them as `Cmd`/`ResumeCmd` (`strand.go:411-412`), and `revivalCmd` replays them (`lock.go:87`). Reed's dead-pane check compares the start shell with the foreground command (`apply.go:53`); the foreground process is now `lym`, so that check still works. Covered.
- **Roles left out of the exemption list, whose agents start panes.** The webster implementer (Merriam, `websterengine/roles.go:34`) and weaver batch sessions are told to run `lym gate card-verify` (`contracts/stencils/webster/webster-body-implementer.md:99`, `contracts/stencils/weaver/weaver-template-batch.md:105`). In a narrowed session the fixer that call starts cannot reach tmux (`gatecli/cardfixer.go:126-143`). **Not covered.**
- **A new pane line that names the lym binary** (`SessionLaunchLine`). `PATTERN-child-processes` requires such a line to resolve the binary through `selfexec.LymBinary`. **Not covered.**
- **The farm path built in `areacli`.** It uses `lymdirs` and `fabriclayout` names, as `gatecli/farm.go:328` and `farmlisten/state.go:33` already do, and no shared helper exists. Covered.
- **Commit trailers.** None carry `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:`, and none are needed: the task asks for no bug fix and no existing test is loosened. Covered.
- **README, glossary, `template.yaml` and `docs/sandbox-hub.md` wording on the area.** Nothing in them is made wrong. Covered.

**Findings**

1. **BLOCKING · design · `internal/areaengine/session.go:33-37` (`hubWideRoles`).**
   - **Summary:** the exempt roles are orch, driver, tackler and piecer, and the comment says each of them "starts panes through the hub's tmux server". The webster implementer (`lym:<slug>:webster`) and weaver batch sessions also start panes, and they narrow.
   - **How it breaks:** their stencils make them run `lym gate card-verify`. A red card gate hands off to a cold fixer that `newCardFixer` starts through `reedengine.New` and `AddStrand` on the hub's tmux server. A narrowed session gets no connect on that socket, so the fixer never starts there.
   - **Evidence:** `contracts/stencils/webster/webster-body-implementer.md:99`, `contracts/stencils/weaver/weaver-template-batch.md:105`, `internal/gatecli/cardfixer.go:126-143` and `:199-207`, `internal/websterengine/roles.go:34`.
2. **BLOCKING · consistency · `internal/areaengine/session.go:119` (`SessionLaunchLine`).**
   - **Summary:** the new pane line names the lym binary as a bare `sh.Invoke("lym")`.
   - **Rule:** `PATTERN-child-processes` says a command that names this lym binary for a pane resolves it through `selfexec.LymBinary` or `selfexec.ResolveLymBinary`.
   - **Caveat:** `endSessionLine` in `open.go:64` and `panebin.go:128` already use the bare name, and reed's launch script puts the binary's directory first on `PATH`. The rule text still covers this new site, so this needs your ruling.
   - **Evidence:** `pattern/PATTERN-child-processes.md:16-18`, `internal/areaengine/session.go:119`.

**Tool calls**
1. Searched for `servedVerbs`/`VerbDeploy` uses and the files listing area hidden verbs, to find who asserts the verb lists; the manifest didn't name them.
2. Searched four `pattern/` backgrounds and `areaengine/env.go` for the rules the change touches; I hadn't read those backgrounds yet.
3. Read the `PATTERN-child-processes` rule text and searched stencils and docs for area wording and card-gate mentions, which weren't in my context.
4. Searched README, glossary, `template.yaml` and the card-verify stencils for wording the change makes stale, and for the card fixer's reed setup, to confirm it starts a pane.
5. Read the README closed-area section to check it wasn't made wrong.
6. Searched for an existing farm-directory helper, to check the `PATTERN-lym-files` naming rule.

I created no throwaway repositories.
