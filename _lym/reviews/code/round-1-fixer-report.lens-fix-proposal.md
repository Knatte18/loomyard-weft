```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal — challenging each finding the fixer applied as proposed (F1, F2, F3, F4, F6, F7, F8).

**[MEDIUM] F3: `docs/overview.md` says `lym reed attach` from a host shell refuses with `lym area start`'s refusal, but the code refuses another way.**
- Changed text: "`lym beam start`, `lym s` and `lym reed attach` from a host shell refuse with `lym area start`'s refusal, which names turning `area.enabled` off".
- Evidence: `lym reed attach` is exempt from the guard (`internal/areacli/guard.go`, `{path: "reed attach"}`).
- From a host shell it goes `findAreaAttachment` → `areacli.Attach` (`internal/areacli/attach.go:64-90`), and `areaengine.Dial(p.stateDir)` fails first (`internal/areaengine/client.go:42`).
- That refusal reads "area: no supervisor is recorded in …; way forward: run `lym area start` from a host shell" (`client.go:23`). It never runs `CheckConfinement`, so the attach refusal does not name turning `area.enabled` off. It sends the operator to `lym area start` instead, which then refuses.
- The review's proposal took this claim from the review's own summary ("each … now ends at `CheckConfinement` or at a missing supervisor") but dropped the missing-supervisor case.
- Suggested fix: say `lym beam start` and `lym s` refuse with `lym area start`'s refusal, and `lym reed attach` refuses because no supervisor runs.

**[MEDIUM] F4: the restored `### First boot` section in `docs/area-contract.md` lists steps that cannot be carried out today.**
- Step 1 says "With the area started, run `lym reed attach` …" and step 4 says "run `lym beam start` again".
- The same page's opening (lines 7-9) says `lym area start` refuses and "no hub runs in an area until lym hands its area to tenter".
- No area can be started, so a reader who follows the section fails at step 1, and the page contradicts itself.
- The section describes lym code that is kept, so restoring it can be right, but it needs a lead line saying the flow applies once lym calls tenter. As written, it states a walk the code does not support today.

**F1, F2, F6, F7, F8: no case found where the proposal is wrong.**
- F2: `HubRefusal` reaches its last return only when `AreaOn` is true. There `CheckConfinement`'s way forward (turn the area off) holds, and once it is off the stale-process branch names `lym area stop`.
- F6: `AreaOn` (`internal/areaengine/config.go:117-126`) is the file-exists-and-enabled test the proposal assumes, so its two branches split as intended.

Further calls, each for something my context lacked:
1. `internal/areaengine/config.go` (the `AreaOn` body) and grep for the host attach and beam-start paths, to check the F6 premise and the F3 claim.
2. `internal/reedcli/areaattach.go:40-130`, to see what a host `lym reed attach` over an area hub does.
3. Grep of `areacli.Attach`, to find the refusal that path reaches.
4. Grep of `areaengine.Dial`'s error text, for the refusal wording.
5. Grep of `startWayForward`, for the way forward that refusal names.

I created no throwaway repositories.
