```yaml
lens: fix-code-consistency
outcome: reported
```

Checked the F2–F7 change set for agreement with its surroundings.

Sets left unchecked: none.

- **LOW** — `_lym/landing/summary.md` (with `contracts/stencils/shed/shed-template-driver.md:54`): the change description never says the shed driver's launch prompt changed.
  The F4 fix rewrote how the driver waits for its loop job, dropping `wait <pid>`.
  The summary mentions the driver only as the reason the background exception applies to every role, so a reader of the landing would not learn that its prompt text changed.

No other disagreement found:
- **F4:** my search of `contracts` for `wait <`, `wait $`, `$!`, `nohup`, `setsid`, `kill -0` and a trailing `&` found only the two edit directives' bans besides unrelated `wait` commands.
  No other prompt still needs a `&` launch among those patterns, and no Go or markdown file still says `wait <pid>`.
- **F5:** no test or doc quotes the old `--rate not below 0` message.
- **F6:** the other descriptions of the package (the module entry in `docs/overview.md`, `docs/languages.md`) do not contradict the new tree line.

Tool calls (3):
- grep of `contracts` for backgrounding and wait idioms: the F4 set was not in my context.
- grep for `DefaultRate`, the refusal wording, `wait <pid>`, `MeasuredRate` and `measurements.json`: the other users of the changed text were not shown.
- grep for descriptions of `rewriteengine` in docs and contracts: the F6 sibling listings were not shown.

No throwaway repository was created.
