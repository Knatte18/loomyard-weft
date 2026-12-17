---
round: 1
focus:
  - "Write guard on board.intake_trusted_logins (internal/configcli/hubwide.go refuseAgentTrustedLoginsWrite and its call in configcli.go dispatch): settle whether it holds against the record's line that a run session or an agent cannot add a login, across every lym route that can write the key: each layer, --set and --unset key spellings, editor and other config writers, and any path that skips dispatch."
  - "Where the trusted list is read from: internal/boardcli/cli.go passes config.IntakeTrustedLogins and internal/beamcli/dobbyintake.go reads boardengine.HubConfig. Settle whether both resolve the same value from the same layers for every caller and worktree, whether a layer some session can write reaches either, and what a config load failure now does to the dobby's intake listing."
  - "Trust verdict coverage: settle whether every path that imports, closes, lists or starts on an issue (each hubissues.Open or New caller, and the stored Untrusted verdict in the intake record) uses the configured list, and whether the matching in internal/hubissues/hubissues.go is right for the token login, listed logins and unnamed or malformed entries."
  - "Texts describing who is trusted and who may set the key: settle whether the role file, stencil, help texts, docs, template comments, refusal messages and the vet-issue autonomy row agree with each other and with the code, including the command the operator is told to run and where to run it, and follow the repository's wording and comment rules."
  - "Commit 2d12d7bd4 (boardcli tests reseeded onto shared boards): settle whether its claim that every row and assertion stays is true, and whether shared state lets any row pass without exercising what its name says."
  - "Guard tests: settle whether the tests cover the refusal's distinct branches (agent strand, inside a tent, unset, entry-under-key) without depending on the environment the test run happens to have."
---

Seed focus for round 1, drawn from the committed diff and the decision record.
The record holds only a Goal, so its Idea and operator decision are the answer key.
