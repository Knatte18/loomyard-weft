```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix round changed (fix-code-correctness lens).

No findings.

What I traced:
- **`outsideAreaCause`** (`internal/hubgeom/areaboot.go`), one input per path:
  - If the area file exists and `area.enabled` is on, `AreaOn` returns true and the cause is `CheckConfinement()`.
  - If the area file is gone, `AreaOn` returns false with no error, so the cause is the stale message with the `lym area stop` way forward.
  - If the file exists but the switch is off, `Enabled` returns false and the result is the same stale message.
  - If the stat of the area file or the read of the config fails, `AreaOn` returns that error. It becomes the wrapped cause, so the start is still refused, now naming the failed read.
  - If `AbsoluteUserConfigDir` fails or does not resolve, the cause is the resolve error. `areaStanding` has already resolved the same directory on this path, so this case cannot happen here in practice.
- **`refuseBootOutsideArea(hubPath)`** has one caller, `areaBoot`. The closure there captures `hubPath`, which is the function's parameter and is not reassigned, so the capture is correct. Nothing else refers to the old function value with no arguments.
- **`RefuseSpawnOutsideArea`**: the `outside` branch now wraps `outsideAreaCause`. Its signature did not change, so its callers are unaffected.
- **`HubRefusal`** (`internal/areacli/guard.go`): the branch where the area is on now wraps `CheckConfinement()` with `%w`, and the branch where it is off is unchanged. No test in the repository matches either refusal string in `areaboot.go`, so no test is left stale.
- **`TestAreaHubRefusal`**: its `hubWayForward` fragment, `confinement lives in tenter`, appears in the text `CheckConfinement` returns. The fixer's red-check broke the wrapped cause, and the 5 subtests that use the fragment failed. The test therefore fails while the defect is in place.

I created no throwaway repository.

Tool calls:
1. Read `AreaOn` and `Enabled` in `internal/areaengine/config.go`, and grepped for callers of the changed refusals and for tests that pin their text. My context held only the first lines of `AreaOn` and no list of callers.
