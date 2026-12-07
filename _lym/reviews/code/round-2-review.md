---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: offerDrafts now carries over every record.Offered slug that namesDraft still finds on the board, so a failed level read, a dropped level or an ancestor park keeps the fingerprint, and only a fingerprint change re-offers; the test's lone row pins it.
  - id: F2
    status: resolved
    answer: The project branch of planOffers now also requires offered(project.Slug), so the level that qualifies a project unit and the level dispatch reads for the item's slug are the same; Level resolves a project slug through TaskSettingChainFromBoard, which walks any board entry.
  - id: F3
    status: resolved
    answer: The stencil now says set-deps replaces the whole list and has the orch pass every entry the line says the task depends on before adding the module-label tasks and the body's entries.
  - id: F4
    status: resolved
    answer: "Accepted the fixer's wording: the stencil has the orch add each still open draft it released from another offer that shares a module label, and order two members of one project sharing one, which orders drafts whether offered in one tick or separately."
  - id: F5
    status: resolved
    answer: "The change description's Merge danger section now reads Door: one-way."
  - id: F6
    status: resolved
    answer: The test now asserts the offer of blocked names no module-label wait, since blocker already waits on it.
  - id: F7
    status: resolved
    answer: Accepted the fixer's wording; the landing notice is the status line orch-role.md's After landing section names, and its Reaching Slack section keeps status lines in the pane.
---

The fixes to the seven prior findings hold, and this round raises no new finding.
The tier0 and tier1 gate runs of `./internal/autonomyengine` pass, the release test included.

## Focus answers

**Record of offered drafts (`offerDrafts`).**
A slug enters `Offered` once its offer reaches the orch, or on a later tick when the plan forms it with the recorded fingerprint.
It leaves only when `namesDraft` no longer finds it on the board as a draft task, or as a project with a draft member.
An unchanged draft is not mailed again after a failed level read, a level that drops and returns, or a park on an ancestor:
the carry-over loop keeps its fingerprint, and the ancestor's park is not among the hashed entries.
A changed entry is always offered once it qualifies again, since the old fingerprint stays and differs from the new one.
A failed dispatch or fingerprint keeps the old value, so the next tick retries.
A project whose members change gets a new `Tasks` list and so a new fingerprint.
A released and re-drafted entry passes through a tick where `namesDraft` is false, or carries a changed `status`/`released`, so it is offered once.
The fingerprint marshals `boardengine.Task`, whose fields are stored values; `Unknown` is excluded and `RunSettings` marshals with sorted keys, so the hash is stable between ticks.
A record write that fails after a successful mail re-mails the offer on the next tick, which is a rare duplicate, not a defect at incremental severity.

**Agreeing levels.**
A task unit qualifies on `offered(task.Slug)` and a project unit on `offered(project.Slug)` and each member's.
`dispatch` and `closingStencilOf` both read `Level(item.Slug)`, the same slug.
A project and its draft members with different levels produce no offer unless all of them read `full`, so the frame always matches the level that qualified the unit.
The beamcli wiring resolves a project slug through `TaskSettingChainFromBoard`, which walks any board entry.

**Stencil `depends_on` rules.**
Read literally, the stencil keeps each draft's existing entries, since it says set-deps replaces the whole list.
It orders drafts on one module when they come in separate offers, and members of one project sharing a label.
`lym board get <slug>`, `lym board set-deps` and `lym board set-status '{"slug":"<slug>","status":null}'` exist and do what the stencil says;
a project's null status releases its draft members, as `stepProjectRelease` pins.

## Rejected

- The stencil's orch-added waits on earlier-released drafts carry no cycle exclusion of their own, unlike the module's line.
  A cycle needs the earlier draft to wait already on the later one through its own list or body; the board refuses the write loudly, so no state is corrupted.
  That falls below the incremental round's BLOCKING bar.
