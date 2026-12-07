```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set a review finding rests on (fix-affected-set).

**Unchecked list:**
- F1 and F10 are single sites, not sets.
- F8 is a single site.
- F2, F3, F4, F5, F6, F7 and F9 were searched. F3 and F8 needed no search beyond the changed code in context, because every error of `writeFarmMachineSetup` passes through the one `UpdateJSON` return.

**Findings:**

1. **LOW**, F4. Changed text: `docs/gate-farm.md` now says the script authorizes each public key the paired hubs' `ssh` offers.
   - Summary: its twin in `docs/overview.md` still states a single key.
   - Evidence: `docs/overview.md:1174` reads "and authorizes the hub machine's key for the farm user alone".

2. **LOW**, F6. Changed text: `internal/gatecli/farmmachine.go`, `lackingPackages` and `renderPackagesProbe`, which now count a provided (virtual) name as held.
   - Summary: the setup script's own held-package check still counts by real package name only, so the two disagree on a virtual name.
   - Evidence: step 3 in `internal/gatecli/farmssh.go` compares the count of `dpkg-query -W ... {packages} | grep ' installed$'` with `wc -w` of `{packages}`. A virtual name prints no line, so every script run goes on to `apt-get update && apt-get install` even when `pair` says the farm holds everything.
   - Not verified: whether `apt-get install` of a virtual name with several providers fails the step.

No other gaps:
- **F2:** no other text says that a root-paired start fails.
- **F5:** the remaining "answers over SSH" farm-start text is on the `errFarmUnreachable` branch alone.
- **F7:** nothing else reads `farm_trusts_key`.
- **F9:** `pair` has one `UserStateDir` refusal.

**Tool calls:**
1. `git grep` for singular-key wording in docs and gatecli: my context held only some of those files and spans. The output was truncated to a preview.
2. `git grep` for the start-failure and refused-key wording, `farm_trusts_key` and `UserStateDir()`: sites outside the spans read were unknown.
3. `git grep` for the farm machine record and dpkg wording: looking for twins in docs. The output was truncated to a preview and I drew nothing from it.
4. `git grep` for key wording in `docs/overview.md`, `pattern/PATTERN-gate-farm.md` and `lymdirs/dirs.go`: call 1's truncated output hid the overview lines.

No throwaway repositories were created.
