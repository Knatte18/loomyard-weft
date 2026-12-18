---
round: 1
focus:
  - "internal/boardcli/runsettings.go: does a run session get to set `profile` only on a hub listed in its own hub's `creel.sandbox_hubs`, on both create and later upsert, and never on its own hub or an unlisted hub?"
  - "internal/boardcli/runsettings.go and internal/boardengine/board.go: is a profile whose block sets `beam.autonomy` refused to a run session on every hub, including sandbox hubs, on create and on upsert, and is the check made against the profile's resolved block rather than only its name?"
  - "internal/boardengine/config.go and board.go: how is the sandbox hub list read and matched (own hub vs target hub, empty or missing list, name normalisation), and can a run session bypass the check by naming the hub differently or by an upsert that changes the target hub?"
  - "internal/boardcli/verbs_test.go: do the new tests cover the allowed case, the own-hub refusal, the unlisted-hub refusal, the autonomy refusal, and both create and upsert, and do they still assert what their names say?"
  - "doc.go files in boardcli, boardengine and sandboxhub: do the doc comments match the new behaviour and the repository's comment conventions, with no stale statement that a run session never sets a profile?"
  - "Scope against the answer key: does the diff change anything beyond admitting `profile` for run sessions on sandbox hubs, such as other fields, other session kinds, or loosened existing checks?"
---

Seed focus for round 1, drawn from the decision record's Goal section and the diff's file list.
