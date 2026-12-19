```yaml
lens: way-forward
outcome: reported
```

Findings, way-forward lens:

1. **MEDIUM**, Shared Decisions "baselines and test counts", cards 8, 10, 12, 13, 14, 15, 16, 17 and 18. The baseline raise these cards name would be refused, so the test-count finding it is meant to clear stays.
   - Each of these cards runs `lym gate baseline raise internal/<pkg> --reason …` with a directory path. Examples: card 8 `internal/landingshed`, card 10 `internal/fabriccore`, card 17 `internal/gitrepo`.
   - D8 says the verb refuses a directory path and takes the import path. `lym gate baseline raise --help` confirms it: "each named Go test package … named as go test -json names it".
   - From the state that refusal leaves, the gate's test-count failure is not cleared. Only card 2 uses `github.com/Knatte18/loomyard/internal/landingcore`.
   - Fix: name every raise by its import path, `github.com/Knatte18/loomyard/internal/<pkg>`.

2. **MEDIUM**, card 22, step 2. The way forward for the `TestChangeAnchor` rows it keeps cannot reach their refusals.
   - The kept rows are those over the reed, dobbies, hibernation, relay and gates seams. Step 2 has `anchorFake.deps` fill the removed fabric, board and lock seams "from the real readers over a temporary directory".
   - In `refuseAnchorChange` (`internal/fabriccli#refuseAnchorChange`, anchor.go:212-251), the owner and move-record reads come before the reed, driver-lock and batten checks. In `refuseLiveDobbies` (anchor.go:322-368), the prime's hub reads come first.
   - A real board or fabric reader over a temporary directory with no hub errors or refuses at those earlier checks. The kept rows then stop before the refusal they pin.
   - Real readers over a fake directory are also a hand-built stand-in setup. The step names no reachable state for the kept rows.

3. **LOW**, card 13 against card 22. The order of the anchor refusals can change once the core takes part of them.
   - `AnchorOwnerRefusal` takes the move record, foreign owner and driver lock checks. The CLI "keeps the reed, batten and dobby checks of `refuseAnchorChange` where they are".
   - In anchor.go:212-251 the reed check sits between the owner check and the driver-lock check, with refusals at :235, :240 and :245.
   - The card does not say the core answers which read is due next, as Shared Decisions "staged facts" requires. A run that trips two checks could get a different refusal first.

4. **LOW**, card 19. It names no next step when a redundancy run itself fails, for example on memory, the machine-wide lock, or a build failure.
   - The cut cards 20 to 23 read the saved file. If a run fails, there is no file, and the cards say nothing about what to do.
   - Fix: run the package again alone; if it still fails, name the package in `## Redundancy runs` and keep its candidate tests.

5. **LOW**, card 17. One of the planned "recorded" stderr texts is not real git output.
   - The auth-failure stderr is to be made "through an `ext::` remote". An `ext::` remote prints what its script prints, so that text is written by hand, not recorded from git.
   - That contradicts the inventory row (fabric-batten.md:42, "Recorded stderr with source lines") and D3's rule against hand-written lines.
   - The card's next step for that row does not produce a valid recording.

6. **LOW**, card 1 and card 24. The decision that names the package path form is internally consistent: a package that fails twice is named with no figure. Card 24 can also raise a package past its cost baseline only after it reads the figure. If that raise uses the directory form, finding 1 applies there too.

Every refusal that cards 2 to 7, 10 to 13, 15 and 17 move keeps its existing words and next step, so no moved refusal loses its way forward. No card adds a new refusal or recovery path.

Tool calls:
- `lym gate baseline raise --help`: my context had D8's claim that the verb refuses a directory path, but not the verb's own argument form.
