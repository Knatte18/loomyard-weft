---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/tenterbudget.go:137
    summary: The alert names the hub by its container directory (such as lym-test-LYMHUB), not by the hub name the repository uses everywhere else (lym-test), and the test fixture's suffix-less HubRoot hides it.
    fix: "In internal/dobbyengine/tenterbudget.go, set budgetSource.hub to strings.TrimSuffix(filepath.Base(d.geom.HubRoot), fabriclayout.HubSuffix), the form internal/creelcli/tenting.go:53 and internal/fabricengine/clone.go:52 use, and import github.com/Knatte18/loomyard/internal/fabriclayout (already a transitive dependency of dobbyengine, so no cycle; strings is already imported). In internal/dobbyengine/tenterbudget_test.go's newTenterBudgetHarness read, change HubRoot from \"/hubs/lym-test\" to \"/hubs/lym-test-LYMHUB\", the shape internal/hubgeom/dobbygeom.go:59 produces from prime.HubPath, and keep attribution's expected \"by the dobby of hub lym-test\", so the test fails on an untrimmed name."
---

The diff does what the amended entry asks.
`Relay.Hand` now signs an item handed with no sender with the relay's own program.
The budget line names tenter's start id, the events file and the reading hub, and it says the file is shared.
Item 3 is dropped, as the parent decided.
One defect remains: the hub name the line prints.

### [MEDIUM] Budget alert names the hub container, not the hub

**Location:** `internal/dobbyengine/tenterbudget.go:137`

**Issue:** `budgetSource.hub` is `filepath.Base(d.geom.HubRoot)`.
`HubRoot` is `prime.HubPath` (`internal/hubgeom/dobbygeom.go:59`), the `<name>-LYMHUB` container that `fabriclayout.HubSuffix` defines (`internal/fabriclayout/hubpaths.go:35-39`).
So a live alert reads "by the dobby of hub lym-test-LYMHUB".
The issue, the orch and every other site in the repository name the hub with the suffix trimmed (`internal/creelcli/tenting.go:53`, `internal/fabricengine/clone.go:52`, `internal/creelcli/slackbridge.go:53`).
The entry asks the line to name the reading dobby's hub, and this is not the name an orch knows its hub by.
The harness sets `HubRoot: "/hubs/lym-test"`, a shape `hubgeom` never produces, so `TestAlertTenterBudgets` passes while hiding the defect.
Both the code-correctness and the code-affected-set lens raised it.
I merged the two into this one finding.

## Rejected

- LOW, empty `start` rendering "tenter start , read from …" (code-correctness): tenter's event writer stamps `start` on every event (`tenter/internal/proxy/events.go:118`), so the case needs a writer that does not exist. Handling it would be a branch for a state the source rules out.
- NIT, `knockoff_relay_test.go:94` passing `Sender: "ly:DOBBY"` (code-affected-set): `Hand` keeps a sender that is already set, so the stand-in stays valid, and that test pins chase behaviour, not the sender. Nothing is wrong.

## Focus answers

- `Hand`'s default sender: of all the readers of `Item.Sender`, only the forward file's quote line reads it on the `Hand` path. `batchHeldNotice` and `offerAnswerer` run only from `forwardPost` (`mailbox.go:313,330`). The relay record's `Asker` is set only for `KindQuestion`, which no dobby seam hands (`dobbydeps.go:444-600`). `holdOperatorHalt` and `forwardFileName` do not read the sender. The docs and `relayer_test.go` agree. Not a defect.
- `Deps.Sender` is the relay's scoped `RELAY` program (`dobbyrelay.go:54`). The forward is the relay's own mail, and no separate dobby program sends it, so signing it as the relay matches the decision's "dobby's program". Not a defect.
- The hub name is F1.
- The start field matches tenter's `start` key. An empty value cannot occur (see Rejected). The longer line holds only an events path and a hub name, and both destinations already take free text. Not a defect.
- The docs match the code. The rewording in `dobbyengine/doc.go` keeps the meaning of each rule it compresses: a refusal and a failed post each leave the episode open for the next tick, and a hold whose stall chase was sent gets no notice. The file stands at the 1000-line cap. Not a defect.
