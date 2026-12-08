```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that each set-premise fix (F1, F2, F3, F4, F6, F7) covers every member of its set.

Unchecked findings: none. F5 is a decision finding and F8 has a single site, so neither has a set to search.

**[LOW] Twin of F3's premise left in beamcli's own docs**
- Changed text: `docs/overview.md`, the rewritten lines 1098-1100, which now say a host `lym beam start` over an area hub refuses with `lym area start`'s refusal.
- Issue: two sites in code still describe a host start that works, and a third still describes the exemption that way.
- Evidence:
  - `internal/beamcli/cli.go:364`, the help text, says "From a host shell over a hub whose area is on, it starts the area and runs inside it."
  - `internal/beamcli/doc.go:9` says "from a host shell over a hub whose area is on starts the area and runs inside it;".
  - `internal/areacli/guard.go:37`, in the file F2 changed, says "The beam start is exempt so that it starts the area and runs inside it, as BeamStartFromHost does."
- Fix: say that it attempts the area start and, while the confinement waits on tenter, ends at that start's refusal.

Every other set is fully covered:
- **F1:** a grep for `lym area session`, `ABI 9 ruleset` and `attach client` in the research preambles and index found only the rewritten text. The other hits are report bodies, which the review asked to leave as they are.
- **F2:** no Go file or test still holds `hubServerWayForward` or the old wording. The one other phrase match, in `record-bolt-holds-catch-up.md:71`, is about dobby starts and has nothing to do with the refusal.
- **F6:** both `outside` branches call `outsideAreaCause` (`areaboot.go:37` through `refuseBootOutsideArea` at `:170`, and `areaboot.go:95`). No test pins the old texts.
- **F4:** `overview.md:1114-1116` hold again, because `area-contract.md` now covers zsh, fish and the first boot.
- **F7:** in the index, `machinecost probe -landlock` and `survey_linux_test` each appear only with "at the study's commit".

Throwaway repositories created: none.

Tool calls:
1. Grep of `docs/research` for the parts F1 names as removed: the outcomes outside the edited spans were not in context.
2. Grep of the repository for the old host way-forward text: needed to find copies other than `guard.go` and the integration test.
3. Grep of the docs for the overview phrases from F3 and F4 and the removed instruments from F7: only the edited spans were in context.
4. Grep of the Go code for the refusal texts and for `refuseBootOutsideArea`: needed to find any test or caller pinning them.
5. Grep of `internal` and `cmd` for comments claiming a host start runs the area: needed to find twins of F3 in code.
