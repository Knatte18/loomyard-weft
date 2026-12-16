```yaml
lens: code-correctness
outcome: reported
```

Task: review the diff through the code-correctness lens.

**Traced cases:**
- `specConfined` (`tenter.go:605`). I ran OutsideTenter=true with the switch on and a tenter found: it returns false. With OutsideTenter=false it returns whatever `launchConfined` returns. Correct.
- `prepareLaunch` (`tenter.go:584`). Orch spec, switch on, tenter found: Confined is false, and `launchWithTenter` takes the `!confined` branch. Because `look()` is not empty it returns the launch unwrapped with no check start, so the prime refusal is never reached. Correct.
- `launchWithTenter` (`tenter.go:662`). OutsideTenter set, switch on, no lym binary: it logs the "starts without tenter" warning and the launch goes on. The warning gives the missing binary as the reason, but `_lym/landing/summary.md` says this was deliberate. With `r.tenter.required` set it would refuse, but only `loomcli/brokerrun.go:421` calls `RequireTenter`. The orch runner, built at `orchcli/cli.go:304`, does not call it, so that branch is unreachable for the orch. Correct.
- `checkResume` (`crashresume.go:36`). A resume of the orch session: `confined` is false, so the transcript is carried into the real account directory. Correct.
- `relaunchForReprompt` (`relaunch.go:67`). It uses `run.spec`, which still holds OutsideTenter, and the record update leaves OutsideTenter in place. Correct.
- `accountrelaunch` (`relaunchSpec` → `prepareLaunch`, `accountrelaunch.go:310`). The spec comes from `run.spec`, so the flag is kept. Correct.
- `launch` (`run.go:795`). The RunState copies `spec.OutsideTenter`, and Tented comes from `launch.Tented`, which is false. Correct.
- `TentingChanged` (`tentingrestart.go:71`).
  - OutsideTenter=true, Tented=false, switch turned on: `want` is false, which equals Tented, so it reports no change. Correct.
  - OutsideTenter=true with Tented=true (a record a revival marked tented by mistake): `want` is false, so it reports true and the restart takes the session out of tenter. Correct.
  - A FindRun failure is returned as an error, as before. Correct.
- `restartOnTentingChange` (`tentingrestart.go:111`). `outside` is read under `recordMu`, and `want` is computed the same way as in `TentingChanged`. With OutsideTenter=true it never restarts the session into tenter. Correct.
- `reviveRecordingTented` / `strandKeptOutsideTenter` (`tenter.go:383`, `:428`):
  - Record has OutsideTenter, switch on, tenter found: `cfg.Tenting` becomes false, so `on` is false. The link check is skipped, `reviveLine` drops the wrap, and the record is marked untented. Correct.
  - Same, but through `RevivalWrapRequiringTenter`: the switch now counts as off, so the line runs without tenter and nothing is refused. Correct.
  - An unreadable run directory beside the orch's own: `findRunByStrand` skips it and still finds the match. Correct.
  - The orch's own `run.json` is damaged or unreadable: the error is dropped and the strand counts as not kept outside. The revival then wraps the line, and in the prime it hits the prime refusal, whose way forward names the host shell or the switch off rather than the damaged record. See finding 1.
  - A strand with several run records: the strand guid is unique per run, and a resume or relaunch writes a new guid, so the first match is the right one. Correct.
- `Open` (`open.go:208`). It takes an `OpenSpec`, which has no OutsideTenter field, so no caller can ask Open for an unconfined launch. The orch never opens a session through `Open`. Using `launchConfined` there is consistent; not a defect.
- `startBrokered` / `specOf` (`strandbroker/client.go`). A tented caller's OutsideTenter is not forwarded, so the session stays tented. This fails safe, and the orch's `start` is not brokered. No correctness defect; the broker's refuse-don't-drop rule is left to the affected-set lens.

**Findings**

1. **LOW**, design: `internal/shuttleengine/tenter.go:428` (`strandKeptOutsideTenter`). When the run record lookup fails for any reason other than "no record", for example a damaged `run.json` for the orch's own strand, the error is swallowed. The revival is then wrapped in tenter, and in the prime it is refused with the prime refusal's way forward (host shell or switch off) instead of the real cause, an unreadable run record. Evidence: `tenter.go:428-430` drops `err`; `rundir.go` `findRunByStrand` returns a non-`ErrNoRunRecord` error when directories are unreadable; `tenter.go:205-218` builds the prime refusal text. Fix: when the error is not `ErrNoRunRecord`, log it at Warn or return it as the revival's error with the way forward, so the record is named.

No other correctness defects found.

**Tool calls**
- `sed tentingrestart.go:55-130` and grep of `strandSessionOwner` / `recordRevivalTented`: the bodies of `TentingChanged` and the revival record helpers, which were not in my context.
- grep of `RequireTenter` callers and the orch runner's construction: to check whether the `required` branch can reach an OutsideTenter launch.

I created no throwaway repositories.
