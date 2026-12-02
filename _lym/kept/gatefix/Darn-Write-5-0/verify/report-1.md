The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/gatecli/doc.go:464: wrapped break: // A tier with `gate.tiers.<tier>.farm: false` stays on this machine whatever `beam.gate_host` says,
