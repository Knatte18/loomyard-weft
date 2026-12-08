---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed overview text said `lym reed attach` from a host shell refuses with `lym area start`'s refusal; the self-check found it refuses earlier, at the missing supervisor (internal/areaengine/client.go:23), so the rewrite says `lym beam start` and `lym s` refuse with the start's refusal and `lym reed attach` because no supervisor runs. The line 426 change is as proposed."
  - id: F4
    disposition: fixed-differently
    reason: "Restored every sentence and the First boot section as proposed, and added a lead line to First boot saying the walk applies once an area can start, since its step 1 needs a started area and docs/area-contract.md:8-9 says no area starts until lym calls tenter."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
---

# Fixer report — code review round 1

## Changes

- **F1** (`616f098b7`): the outcomes of `area-access-probes-2026-12.md` and `landlock-abi9-kernel-2026-11-30.md`, and their index entries in `docs/research/README.md`, now say question 5 is open again since `lym area session` was removed, and that Stage 1's supervisor and socket grants stand while its ABI 9 ruleset and the attach client's restriction were removed. Both statuses are unchanged, and the report bodies are untouched.
- **F7** (`616f098b7`, the same commit as F1 because both touch `docs/research/README.md`): the cost study's index entry now names `tools/machinecost probe -landlock` "at the study's commit".
- **F2** (`37e4da2ad`): the `hubServerWayForward` constant is deleted. `HubRefusal` now wraps `areaengine.CheckConfinement()` and its doc comment is updated. `TestAreaHubRefusal`'s `hubWayForward` is now `confinement lives in tenter`.
  - Red-checked: with the wrapped cause replaced by a fixed string, the 5 subtests that use the fragment failed under `lym gate test --tier 1 ./cmd/lym -- -run TestAreaHubRefusal`. I then restored the code, and `git diff` was empty.
- **F3** (`26c6819ea`, then `5a30c2974` from the self-check), fixed differently, as the frontmatter's reason says. Line 426 now lists `place-window` in place of `session`.
- **F4** (`2f48dae00`, then `24f383665` from the self-check), fixed differently, as the frontmatter's reason says. The `LYM_STATE_HOME` sentence, the three zsh and fish sentences, the `LYM_` `env_keep` sentence and the First boot section are restored, with the login-reason wording changed as proposed.
- **F6** (`09ff3410a`): a new `outsideAreaCause(hubPath)` in `internal/hubgeom/areaboot.go` is used by both `outside` branches. `refuseBootOutsideArea` now takes `hubPath`, and `areaBoot` passes it through a closure.
  - When `AreaOn` reports on, the cause is `CheckConfinement()`.
  - When it reports off, the cause says a process of the area still runs and names `lym area stop`.
  - No test was added: the finding is a design finding, not a coverage gap.
- **F8**: `_lym/landing/summary.md` now has `**Blast radius:** shuttle`. Its "What refuses" section also says how the F2 and F6 refusals changed. `lym loom validate-description` passed. I did not commit it, since `_lym` belongs to the loop.
- **Self-check, sibling docs** (`9fc8780fb`): four places still said a host `lym beam start` starts the area and runs inside it. Each now also says that start refuses while the confinement waits on tenter:
  - `internal/areacli/guard.go`, the `exemptInvocations` comment
  - `internal/areacli/doc.go`, the `BeamStartFromHost` paragraph
  - `internal/beamcli/cli.go`, the `beam start` help
  - `internal/beamcli/doc.go`

- **Gate repair**: `TestCLIForm_EveryCommand` failed after the self-check change, because the `lym beam start` help had grown to 2004 bytes against a cap of 2000. The added clause now reads "until lym calls tenter, that start refuses", which brings the help under the cap.

Gates: tier0 passed for `./internal/hubgeom`, `./internal/areacli` and `./internal/beamcli`, and tier1 passed for `TestAreaHubRefusal`. `go vet` and `lym loom lint-comments` were clean.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency, MEDIUM, First boot steps need a started area: fixed-differently in F4's entry, merged with fix-proposal's matching finding (lead line added).
- fix-consistency, LOW, the `exemptInvocations` comment and `areacli` `doc.go` were left stale: fixed (`9fc8780fb`), merged with fix-affected-set's LOW finding.
- fix-proposal, MEDIUM, F3 wrongly said `lym reed attach` refuses with the start's refusal: fixed (`5a30c2974`).
- fix-proposal, MEDIUM, F4's First boot steps cannot be carried out today: fixed (`24f383665`), merged as above.
- fix-affected-set, LOW, the `beamcli` help and `doc.go` were left stale: fixed (`9fc8780fb`).

## Disputed

None.

## Deferred

None. F5 is a `decision` finding held by the parent, so this report leaves it out.

## Rulings

None reached me this round.
