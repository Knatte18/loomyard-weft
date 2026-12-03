```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find what reads or describes it outside the changed lines, and report whatever the diff leaves wrong.

**Change 1: the new refusal in `refuseLocalWriteBeforeSeedChild`, on the set, unset and editor paths, including the menu (`internal/configcli/menu.go:78`)**
- `internal/boardcli/runsettings.go:113-114`: tells a running pair to use `lym config <module> --layer local --set`, but only when the producer is past Worktree-Create and Seed-Child. That matches the new guard, so it is covered.
- Way-forward messages that send the reader to `--layer local`:
  - `internal/reviewbudget/reviewbudget.go:115` and `internal/shedbuild/entrygate.go:194` fire at rows past Seed-Child (Open-Window, Seed-IDE, Open-IDE and the inner run), so the guard does not refuse them. Covered.
  - `internal/beamcli/autonomytoggle.go:178` and `internal/claudecli/placeaccount.go:80` are unsets in a beam or account context, not in a task's pre-run window. Covered.
- `internal/configcli/doc.go` documents the refusal (changed in the diff). Covered.
- The cobra help text (`internal/configcli/configcli.go:624-629`, `786`) says nothing about refusals of the local layer, and the other refusals are not listed there either. Not required.
- `docs/overview.md:583-588` describes the `--layer` choice and how Seed-Child writes run settings, and does not mention the refusal. No rule names overview.md for this kind of change, so no finding.
- `pattern/PATTERN-config-layers.md:60-63` ("The only removals are Seed-Child rewriting the pair's local layer…") is still true. Covered.

**Change 2: the battenshed comments (`doc.go`, `deps.go`, `seamchild.go`)**
- The stale claims that an override set while the run starts survives are gone from all three files, and grep finds no other text in the repository that states the old behaviour. Covered.
- The new `doc.go` and `deps.go` sentences describe another package's verb. See F1.

**Change 3: the new step in `TestConfigOverRealHub`**
- Nothing outside the test reads it. Covered.

**Commit messages and departures**
- `0a18732e7` carries a `Root-Cause:` trailer that names the defect, an unchecked local write before Seed-Child's rewrite. It holds.
- No `Pattern-Departure:` or `Loosened-Check:` trailers.

**Declared PATTERN changes:** the directive declares none, so there is nothing to land.

Findings:

- **F1**
  - Severity: BLOCKING (the rubric makes every violation of a listed constraint BLOCKING).
  - Class: consistency.
  - Location: `internal/battenshed/doc.go:83-84` and `internal/battenshed/deps.go:378`.
  - Summary: battenshed's `doc.go` now documents the behaviour of another package's verb ("`lym config <module> --layer local` refuses a write in the task worktree until the row is Done"). `PATTERN-code-conventions` says "a package's `doc.go` documents only that package" (`pattern/PATTERN-code-conventions.md:7`). The `deps.go` field comment makes the same claim about the "task worktree's local config writes".
  - Fix: keep battenshed's text to Seed-Child's own behaviour: it rewrites the whole local file it made, so a key set there before the row is Done goes with it. Leave the refusal to `internal/configcli/doc.go`, which already states it.
  - Note: the board entry asks for the `doc.go` Seed-Child paragraph to "match", and that can be done without describing configcli. The constraint wins.
  - Evidence: diff `001-internal-battenshed.diff` lines 11 and 26-27; `pattern/PATTERN-code-conventions.md:3,7`.

I created no throwaway repositories.

Tool calls:
1. Grepped for `layer local` across the repository, for docs naming Seed-Child, and for local-file text in `PATTERN-config-layers`. The context did not hold the readers of the local-layer behaviour.
2. Read the Seed-Child lines in `docs/overview.md`, `claude-accounts.md` and the state map, and the local-files section of `PATTERN-config-layers`. These are docs that describe the changed behaviour.
3. Read `docs/overview.md:580-596`, to check its local-layer paragraph against the new refusal.
4. Read the `pattern/PATTERN-code-conventions.md` background and the config help text for the local layer. Both are rule and help text the context lacked.
