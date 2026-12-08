The verify command failed with exit code 1.

Full log: /home/knatte/Code/loomyard-LYMHUB/account-pick-absent-window/.lym/verify/verify-1.log

Failures:

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestClaude_ShowAccounts/AnAccountThatAdmitsNoSessionIsTakenWhenNoOtherHoldsALogin:
internal/shuttleengine/claudeengine/accountverbs_test.go:433: ShowAccounts() last line = "a fresh auto session gets A [1]: no account with a login admits the session, and it ranks first of them though five_hour forecasts 100% with the session, over the target of 95%; total -0.05: weekly_spend 0 ...

github.com/Knatte18/loomyard/internal/shuttleengine/claudeengine.TestClaude_SetAccount/AutoClearsThePinAndResolvesTheSettingUpTheHub:
internal/shuttleengine/claudeengine/accountverbs_test.go:228: rows = map[task:{Value:auto Letter:A Account:1 Pinned:false}]; want map[task:{Value:auto Letter:B Account:2 Pinned:false}]

gate test: failed runs: tier1 (exit 1); the exit code is tier1's
