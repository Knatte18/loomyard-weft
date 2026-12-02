The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/battencli/overviewaccounts.go:26: wrapped break: // AccountLines draws overview at now: a heading, one line per account, one naming the account a new auto worktree takes,
internal/battencli/overviewaccounts.go:70: line length: // accountBlock draws a window's account block from reads of the accounts, reading them again once accountRefresh has passed.
internal/battencli/overviewaccounts_test.go:15: wrapped break: // TestAccountLines pins the block: each account by its letters and number, an absent window named,
internal/boardengine/doc.go:191: wrapped break: // Each such row names the account by letters and number and any usage-limit block,
internal/shuttleengine/accountkeeper.go:65: wrapped break: // AccountOrder returns the accounts the hub's letters map to, in the order an auto pick for a session of kind and model
internal/shuttleengine/accountkeeper.go:69: wrapped break: // ExplainPicks returns a readable report of the latest account picks on this machine, newest first,
internal/shuttleengine/claudeengine/accountadmit.go:19: wrapped break: // It judges the registered account number at now on the machine-wide usage record, sample log and session ledger,
internal/shuttleengine/claudeengine/accountadmit.go:80: line length: // accountLabel names an account by the hub letters that map to it and its number, such as `A, B [1]`, or `[1]` with no letter.
internal/shuttleengine/claudeengine/accountadmit.go:90: line length: // A window with a reading carries its use, reset and reading time, and is stale once the reading is older than the window.
internal/shuttleengine/claudeengine/accountenv.go:112: wrapped break: // unboundAccount returns the account a launch with no worktree row runs under, auto over every registered account,
internal/shuttleengine/claudeengine/accountpick.go:49: wrapped break: // pickAccount takes the first candidate in order that holds a login, is not excluded and no usage limit blocks,
internal/shuttleengine/claudeengine/accountpick.go:64: line length: // nextAutoPick returns the candidate a worktree that lets the engine pick would take now from order, and why, without writing.
internal/shuttleengine/claudeengine/accountpick_test.go:36: line length: // TestPickAccount pins the take: the first candidate in order with a login, not excluded and not blocked, and its fallback.
internal/shuttleengine/claudeengine/accountrow.go:184: wrapped break: // pickRow returns the auto row of the account the pick's candidate order takes first for session, the fallback on,
internal/shuttleengine/claudeengine/accountverbs.go:234: wrapped break: // Each pick shows its time and the kind and model it was for,
internal/shuttleengine/claudeengine/accountverbs.go:235: wrapped break: // then each account it weighed in its order: whether it was chosen and admitted, its total and each factor's score,
internal/shuttleengine/claudeengine/accountverbs_test.go:228: wrapped break: // each registered account by letter and number with its windows, an absent window, a stale reading and the forecast,
internal/shuttleengine/claudeengine/config.go:103: wrapped break: // So is an account letter or a letter map entry of no valid form, and a pacing block of no valid values,
internal/shuttleengine/claudeengine/doc.go:133: wrapped break: // An account admits one more session of a kind and model when no usage limit blocks it,
internal/shuttleengine/claudeengine/doc.go:137: line length: // A rate is measured from the account's sample log over the rate span, per kind and model, else per kind, else per account.
internal/shuttleengine/claudeengine/doc.go:145: wrapped break: // `weekly_spend` scores the weekly headroom the five-hour windows can reach before the weekly reset,
internal/shuttleengine/claudeengine/doc.go:162: wrapped break: // AccountOverview gives a view outside the engine each registered account by letters and number,
internal/shuttleengine/claudeengine/forecast.go:57: wrapped break: // A tally whose percentage never ticked rates at one point over its active time,
internal/shuttleengine/claudeengine/forecast.go:70: line length: // measureRates tallies the rise of window over each pair of consecutive samples, oldest first, whose earlier one lies at or after since.
internal/shuttleengine/claudeengine/forecast.go:96: wrapped break: // It is the rate of the first of its keys, kind and model, then kind, then the whole account,
internal/shuttleengine/claudeengine/forecast.go:149: wrapped break: // A window whose reset passed counts as fresh, 0% used with its whole length left, and so does every window of an account
internal/shuttleengine/claudeengine/forecast.go:192: line length: // refusal returns why the account admits no more session of the kind and model session names at now, empty when it admits one.
internal/shuttleengine/claudeengine/forecast.go:195: wrapped break: // an account none of whose keys gives a rate also admits only while its active launches and open reservations
internal/shuttleengine/claudeengine/forecast.go:243: wrapped break: // openReservations returns the kind and model of each reservation in ledger on account that is open at now,
internal/shuttleengine/claudeengine/forecast_test.go:1: line length: // forecast_test.go pins the forecast: the rates measured from an account's samples, and the admission of one more session.
internal/shuttleengine/claudeengine/forecast_test.go:20: wrapped break: // sampleAt returns a sample taken ago before forecastNow, each window of windows used to its percentage and resetting at reset,
internal/shuttleengine/claudeengine/forecast_test.go:20: line length: // sampleAt returns a sample taken ago before forecastNow, each window of windows used to its percentage and resetting at reset,
internal/shuttleengine/claudeengine/forecast_test.go:49: wrapped break: // TestMeasureRates pins a key's rate: the rise shared among the launches active at a pair's later sample,
internal/shuttleengine/claudeengine/forecast_test.go:114: wrapped break: // every window that binds forecasts at most the target at its horizon with the session added,
internal/shuttleengine/claudeengine/pacing.go:1: wrapped break: // pacing.go declares claude.pacing, the settings the account forecast, admission and pick read,
internal/shuttleengine/claudeengine/pacing.go:59: wrapped break: // It refuses a target outside (0, 100], a duration that does not parse or is not positive, a fallback cap below 1,
internal/shuttleengine/claudeengine/pickorder.go:1: wrapped break: // pickorder.go holds the account pick's one algorithm: its named factors, their weighted total,
internal/shuttleengine/claudeengine/pickorder.go:82: wrapped break: // windowRoomScore scores the room the five-hour window's forecast with the session leaves under the target,
internal/shuttleengine/claudeengine/pickorder.go:139: wrapped break: // orderCandidates scores each forecast for a session of the kind and model session names,
internal/shuttleengine/claudeengine/sessionledger.go:34: wrapped break: // sessionLedger is the machine-wide record of the launches whose status line has run,
internal/shuttleengine/claudeengine/sessionledger.go:45: wrapped break: // reserveLaunch reserves the launch id on account for session, so the account's burn counts the session
internal/shuttleengine/claudeengine/sessionledger.go:140: wrapped break: // Every other entry whose last activity and newest call both lie more than ledgerPruneAge before now is pruned,
