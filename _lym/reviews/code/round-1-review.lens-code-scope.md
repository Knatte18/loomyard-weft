```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to a goal point of the board entry.

**Per change**
- **C1.** The new report `docs/research/trial-step3-rer-c9a015-decisions.md` (whole file) traces to the Goal's lead line (rerun step 3 on `cs`), to steps 1–5 as recorded actions and to `## Report`.
- **C2.** The new index entry for C1 in `docs/research/README.md` (diff lines 20–22) is forced by C1. `PATTERN-research-preamble` and `docs/research/README.md:35` say each listed study's entry ends with its outcome, and the report is checked only when the index lists it.
- **C3.** The outcome updates are forced by C1, under the convention at `docs/research/README.md:38` and `pattern/PATTERN-research-preamble.md:18-19`. They are:
  - the earlier study's index entry (diff lines 16–19);
  - its preamble `outcome` (diff lines 33–36, `trial-step3-rer-1b9c97-decisions.md:9-11`);
  - the area-trial summary line (diff lines 9–11).

  In each, the rerun and the fix it confirms act on the earlier study. Only the preamble `outcome` changes, and the rest of that report stays as it was.

**Per decision** (the record has no `Added after Discussion` entries and no `## Rulings`)
- **Goal lead** (rerun on `cs` once `tent-local-tcp-blocks-vstest` has landed and is deployed): C1, in its intro and `## Setup`.
- **Step 1** (deployed lym holds `local_tcp: allow`): C1, in its `## Setup` first bullet. It also notes that the hub's approved grants file needed a hand edit.
- **Step 2** (remove `cs-quantity-isnegative` and its pair): C1, in its `## Setup` third bullet. It says the board entry went through `lym sandbox` and the pair was removed by the hub's orch.
- **Step 3** (`tenting=true` via `lym config shuttle --layer default` from prime): C1, in its `## Setup` fourth bullet.
- **Step 4** (one task, one run, no repeats): C1, in its `## Setup` fifth bullet and its `## cs` section. It states the new slug as a departure.
- **Step 5** (turn tenting off on failure): the condition never arose. C1 states that `shuttle.tenting` is on (in `## cs`) and that `cs` keeps tenting on (in the preamble).
- **`## Report`** (outcome, any refusal or test failure text, load during each call): C1 covers all three:
  - the outcome is in the preamble and the summary table;
  - "no refusal" is in `## cs` and "error text: none" is in the table;
  - the load is in the `## Load` table.

  How accurate the load "during each call" readings are is a wording and accuracy question for the handler, not a scope gap.

**Findings:** none. Every change traces to a goal point or is forced by one, and every goal point is built or its departure stated. No commit in the range carries a `Pattern-Departure:` trailer, and none is needed.

Tool calls: none. Everything this lens needed was already in my inherited context.
