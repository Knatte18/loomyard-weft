---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-correctness
    location: internal/reportengine/doc.go:196
    summary: A multi-model session whose top-level cost_usd is null but some of whose models entries are priced adds those priced dollars to its role, its models and the window total while also counting as unpriced, yet doc.go, the CostShare comment and the report cost help say a session of unknown cost adds no dollars.
    fix: "Keep the code and correct the text that describes it. In internal/reportengine/doc.go, replace the line \"A session of unknown cost adds no dollars and counts among the group's unpriced sessions.\" with wording that each model part of a session adds its own known cost, a part of unknown cost adds no dollars, and a group holding such a part counts its session as unpriced; then add that the split's window total can therefore include dollars of runs the cells give no dollar figure. In internal/reportengine/costsplit.go, change the CostShare comment's last line so UnpricedSessions counts the group's sessions with a part of unknown cost, those parts adding nothing to CostUSD (drop the claim that the sessions add nothing). In internal/reportcli/cost.go's Long help, change \"a session of unknown cost counts as unpriced\" to say a session's part of unknown cost adds no dollars and counts it as unpriced, so the split can total more than the cells over the same window. Optionally add a row to TestComputeCostSplitsSpendByRoleAndModel with a session whose cost_usd is null and models is [{opus,0.5},{sonnet,null}]; unverified that the test fails if the part dollars were dropped, since no such row exists today."
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/reportcli/cost.go:34
    summary: The split's mean cost per run divides known dollars by every run the group appears in, priced or not, while the cells' mean divides only by runs of known dollars, and the help calls both a mean cost per run without saying they differ.
    fix: "In internal/reportcli/cost.go's Long help, in the split paragraph, say the mean cost per run is the group's known cost over every run it appears in, unpriced sessions included. Make the same statement in internal/reportengine/doc.go's split paragraph after \"It also gives its mean cost per run.\". The code at internal/reportengine/costsplit.go (MeanUSD: tally.costUSD / float64(tally.runs)) stays as the CostShare comment already documents it; the cell mean at internal/reportengine/cost.go:333 is unchanged."
  - id: F3
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/reportcli/cost.go:23
    summary: The Short help of report cost still names only the per recipe, profile and stored record cells and leaves out the new split by role and model.
    fix: "In internal/reportcli/cost.go, extend the Short string of costCommand so it also says the verb splits the spend by role and model, for example appending \", and the spend split by role and model\" to the current text."
---

### [MEDIUM] Partly priced multi-model sessions add dollars that the docs say they do not

**Location:** `internal/reportengine/doc.go` split paragraph, the `CostShare` comment in `internal/reportengine/costsplit.go`, and the `Long` help in `internal/reportcli/cost.go`.

**Issue:** `fillFromTranscripts` (`internal/shedadapters/sessionusage.go:221-237`) sets the session's top-level `cost_usd` only when every model is priced, but it keeps each priced entry's cost in `models`.
`sessionParts` cuts such a session into its model entries, so `addRun` adds the priced parts' dollars to the role group, the model groups and `totalUSD`, and also counts the session as unpriced in the role group.
Take a session with `models [{opus,0.5},{sonnet,null}]`: its role gets $0.5 and one unpriced session, opus gets $0.5, and sonnet gets one unpriced session.
The behaviour is reasonable, but three texts deny it.
`doc.go` says "A session of unknown cost adds no dollars".
`CostShare` says unpriced sessions "add nothing to CostUSD".
The help says "a session of unknown cost counts as unpriced", and in the same text the cell paragraph says "A run with an unknown session cost enters no dollar figure".
A reader therefore expects the split and the cells to total the same dollars, but the split can total more.
The `ComputeCost` comment says nothing on this point and is not wrong.

### [LOW] The two means per run differ, and the help does not say so

**Location:** `internal/reportcli/cost.go` `Long` help, split paragraph.

**Issue:** `shares` divides the group's known cost by `tally.runs`, which counts unpriced runs too, while `costCell` divides by runs with known dollars (`internal/reportengine/cost.go:333`).
A group whose sessions are mostly unpriced, such as fallback-path sessions recorded under the spec's model name, shows a mean near `0.00`.
The `CostShare` comment states the denominator, but the help and the package doc call both figures a mean cost per run.

### [LOW] Short help omits the split

**Location:** `internal/reportcli/cost.go` `Short`.

**Issue:** The one-line summary in the command listing still describes only the cells.

## Focus answers

- Focus 1, the partly priced multi-model session: reached, and it is F1. `CostShare`, `doc.go` and the help misdescribe it. The `ComputeCost` comment is accurate.
- Focus 2, help consistency between the cell and split paragraphs: F1 covers the dollar totals and F2 the mean.
- Focus 3, the role and model field values:
  - An empty role or model is grouped under `""` and renders as no data in markdown.
  - A zero-token `models` entry, priced at $0, forms its own $0 group that still counts runs.
  - A fallback session takes the spec's model name with unknown cost.
  - Each of these keeps `Runs` and the sums arithmetically correct. The one effect that misleads is the mean, which is F2.
- Focus 4, the skips before `split.addRun`: no defect. `split.addRun` sits after the same since, tag-name, finding and landed skips as the cells. Unsized runs enter both, and a run with no sessions adds nothing to the split.
- Focus 5, test economy and coverage: no finding.
  - `TestComputeCostSplitsSpendByRoleAndModel` covers the computation, the window's exclusion of a non-landed run, the order, the shares and the means. It takes its expected values from literals.
  - The markdown tables are output only a human reads, so they get no test.
  - The JSON envelope keys are unchecked by any test. A break there is no data loss or corrupted state, so the gap is not grounds for a finding.

## Rejected

- code-correctness finding 3, that `omitempty` on `role` and `model` drops the key of an empty-named group: a JSON reader takes an absent key as empty. Removing `omitempty` would add an empty `model` key to every `by_role` entry and an empty `role` key to every `by_model` entry. The split's array names which split an entry belongs to, so its shape is never ambiguous.
- code-scope finding 1, that `unpriced_sessions` is unrequested scope: the field is forced by the Aim's total cost and mean. Without it, a total that silently leaves out unknown costs could not be told apart from a complete one. The cells carry the same qualifier, as their "too few runs" note and their nil dollars show.
