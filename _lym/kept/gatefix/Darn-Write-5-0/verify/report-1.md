The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/shuttleengine/claudeengine/config.go:70: wrapped break: // The retired account keys and the retired pacing target stay admitted in the machine layer, which is never reconciled,
internal/shuttleengine/claudeengine/doc.go:138: wrapped break: // With pacing on, its five-hour window, when its plan has one,
internal/shuttleengine/claudeengine/forecast.go:3: wrapped break: // and an account admits one more session
internal/shuttleengine/claudeengine/forecast.go:97: wrapped break: // It takes the rate of kind and model, else of kind, from the first whose active time reaches minimumActive
internal/shuttleengine/claudeengine/forecast.go:205: wrapped break: // With pacing on, the five-hour window must forecast at most the five-hour target with the session's rate added,
internal/shuttleengine/claudeengine/pickorder.go:62: wrapped break: // Of it, only what the five-hour windows left before the weekly reset can reach,
