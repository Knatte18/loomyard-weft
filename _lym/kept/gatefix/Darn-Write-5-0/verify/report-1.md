The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/shedadapters/multillm.go:181: wrapped break: // a chair that started and died is an engine-level error wrapping shuttleengine.ErrAgentDied,
internal/shedadapters/multillm.go:236: wrapped break: // diedError returns the error a died run's mapping wraps: shuttleengine.ErrAgentDied,
internal/shedtransient/doc.go:14: wrapped break: // They are a never-ready agent start, a lost strand, a fixer whose spawn failed, a refused board claim push,
internal/shuttleengine/doc.go:64: wrapped break: // A died run whose session stood stalled on an API error when it died says so on Result.DeathCause,
internal/shuttleengine/run.go:295: wrapped break: // APIError is the provider's error text from the turn end that ended an OutcomeAPIError run,
