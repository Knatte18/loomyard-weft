```yaml
lens: fix-consistency
outcome: reported
```

Task: check the F2 change set (restored corrupt-token loop in `TestFarmListenAuthenticatesTheFarm`, and the `summary.md` line) for agreement with its surroundings.

**Finding 1 — LOW.** The test's doc comment at `internal/gatecli/farm_integration_linux_test.go:219-220` is stale. It reads "Before it, the listen verb refuses outside a hub, with the farm off, with no listen address and with no token." The restored loop also checks a truncated token and a non-hex token. The comment gives no sign of those two refusals, and the summary line now says the test keeps them. The fix: add "with a truncated token, with a non-hex token" to the sentence.

Everything else agrees:
- The `summary.md` text at line 39 matches the new loop.
- The refusal text in the loop, "holds no farm token; way forward: remove that file", matches `internal/gatecli/pair.go:354`. The `farm.go:134` branch (`ListenTokenInvalid`) prints it through `%v`.
- Nothing else in `_lym/landing/summary.md` or `docs/research` refers to the dropped refusals.

Tool calls:
1. `grep` of `_lym/landing/summary.md` and `docs/research/*.md` for "corrupt", "EnsureFarmToken" and "truncated". I ran it to check for other stale mentions of the dropped refusals, which my context did not show.

No throwaway repositories created.
