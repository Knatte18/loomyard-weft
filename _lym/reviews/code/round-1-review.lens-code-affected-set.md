```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside the lines it touches.

## List: per change, the set found

| Change | Set found | Covered |
| --- | --- | --- |
| A stall is chased each interval, posted after its second chase, and idle and overrun stalls are posted | `doc.go`, `knockoff.go` header, `role-chases.md`, `docs/overview.md` (settlement table, piecer text), `stopclass/actions.go`, piecer and nudge comments | yes |
| same | `template.yaml:19`, the `beam.halt_chase_min` text | **no** (F1) |
| same | `config.go:149-151`, `keynames.go:19-21` | **no** (F1) |
| same | `autonomy-chase-posted.md` | **no** (F2) |
| same | `autonomy-chase-relayed.md`, `autonomy-kind-chase.md`, read on every chase forward | **no** (F2, F3) |
| same | `reportcli` and `reportengine` use of the key as a slow-settle threshold, `docs/hub-view.md:419`, `docs/design/gui/spec.md:110` | unaffected |
| same | `QuestionChaseID`, whose parse stops at the first space after the id, so the repeat tail does not disturb it | yes |
| same | `hubevents` importance, where a chase is routine | unaffected |
| `lym beam chase-wait` | `beamcli/doc.go`, `docs/overview.md`, `role-chases.md`, verb help | yes |
| same | forwarded chase instruction | **no** (F2) |
| same | `beam` group help, `cli.go:41-47` | **no** (F6) |
| `PausePair` signature, `PauseRequest.LymReason`, `Entry.LymReason` | `prepush.go` (both `c.pause` sites), `prepush_test.go`, `tendercli/cli_test.go`, `tendercli/doc.go`, `pauserecord/doc.go` | yes |
| same | other pause writers: `HoldRun` (hold reason), `pauseFromIntent` (a chosen pause), `bolthold.go` (an adopt) | correct without it |
| same | `hibernateengine/wake.go:114` | **no** (F4) |
| Chase and post wording for a batten run | `knockoff_test.go`, `role-chases.md` halt bullet | yes |
| Run notices read a halted batten run's child | `doc.go`, `nudge.go`; `viewcli/runs.go:116` reads the same marker by child state | yes |
| `RunState.ChaseWaits`, `StallState.Chases` and `LastChasedAt` | `sameStall`, `doc.go`, tolerant `UpdateState` | yes |
| Study status | `docs/research/README.md`, preamble | partly (F5) |
| PATTERN entries | none declared; no entry or background describes the stall chase, and the settlement table text changed in code and overview together | yes |
| Commit messages | `Root-Cause:` trailers on all three fixes, no `Pattern-Departure:` needed | yes |

## Findings

**F1. MEDIUM, consistency, `internal/dobbyengine/template.yaml:19`**
- The shipped help text of `beam.halt_chase_min` still states the old behaviour.
- It says the dobby "chases the orch once", that an idle or overrun run is chased "and never posted", and that a stall is posted "this many minutes after the chase".
- All three are now false, and this is the text an operator reads when setting the key.
- The same stale meaning stands at `internal/dobbyengine/config.go:149-151` ("the minutes the chase stands before the stall is posted") and `internal/dobbyengine/keynames.go:19-20`.
- Fix: state the repeat each interval, the post one interval past the second chase for every kind, and the orch's wait.

**F2. MEDIUM, design, `contracts/stencils/autonomy/autonomy-kind-chase.md`**
- The instruction the orch gets with a chase knows neither the wait nor the lym pause stall.
- `ActionAutonomyRoute` is `lym` at both halts and full (`internal/stopclass/actions.go:577-579`), the only levels that chase. So a chase normally arrives as `[autonomy] chase <slug>: <path>` (`internal/autonomyengine/module.go:209-214`).
- `role-chases.md`, the only prompt naming `lym beam chase-wait`, is read "on a line opening `[dobby chase]`" (`contracts/orchrole/orch-role.md:53`).
- The forward tells the orch to "Act on this instruction only" (`autonomy-verdict-orch.md`), and its rules list the stall kinds without the pause and name no wait.
- `autonomy-chase-posted.md:1` also still says a stall "is posted as a knock-off after its chase", which is now after its second.
- Fix: name the lym pause stall and the `chase-wait` verb in `autonomy-kind-chase.md`, and correct the posted line.

**F3. MEDIUM, design, `contracts/stencils/autonomy/autonomy-chase-relayed.md:1`**
- Under `halts`, every chase carries "Relay a stall you find no settling action for yourself as a knock-off" (`internal/autonomyengine/module.go:199-202`).
- That was written for a single chase. The stall is now chased every `beam.halt_chase_min`, 10 minutes by default, so the instruction asks for a fresh `[operator] knock-off` relay on each repeat.
- Nothing tells the orch that a repeat of a stall it already relayed needs no second relay.
- Fix: say that a stall already relayed is not relayed again, and that its chase is answered with `lym beam chase-wait`.

**F4. MEDIUM, design, `internal/hibernateengine/wake.go:114`**
- The hibernate wake pauses each run its origin reconcile stopped, through `tenderengine.PauseRequest{Slug: run.Slug, Grace: pauseGrace}`, with no `LymReason`.
- No one chose that pause: `holdRuns` adds it on its own, and the entries outlive the request (`wake.go:93-118`).
- `CoverageOf` therefore reads it as chosen (`internal/pauserecord/record.go:263-265`), and the watch stays quiet without end. That is the hole cause 2 describes, and its first bullet says "A pause lym sets itself carries its reason."
- The wake notice names the runs once, as the push check's notice did.
- Fix: pass `LymReason` built from `run.WayForward`.

**F5. LOW, consistency, `docs/research/stall-watch-holes.md:8-12`**
- The outcome names no landing commit or slug for the fixes of causes 2, 3 and 4.
- `docs/research/README.md` defines `outcome` as "what was done because of the study, each item with its landing commit or slug", and the other acted-on studies read carry them.
- Fix: add the slug `stall-watch-fixes` to the fixed items.

**F6. NIT, consistency, `internal/beamcli/cli.go:41-47`**
- The `beam` group help says where most verbs run from, and its `Short` lists what the group does; neither mentions answering a chase.
- Fix: add `chase-wait` to the sentence on where verbs run.

## Tool calls

1. `docs/overview.md` 2495-2560 and a search of `pattern/` and `docs/`: only single lines of the overview's chase section were in context, and no rule-document search.
2. Search for copies of the `halt_chase_min` text, the piecer stencil, and consumers of the run notices: none had been read.
3. Verb mentions across the repository, the `cli.go` header and the research README's preamble rule: the last two were not in context.
4. The `ActionAutonomyRoute` row, `autonomy-verdict-orch.md`, the `beam` group help and `pauserecord/hold.go`: needed to see which prompt a routed chase carries.
5. The opening of `hibernateengine/wake.go` and the outcomes of other acted-on studies: only the pause call itself was in context.

I created no throwaway repository.
