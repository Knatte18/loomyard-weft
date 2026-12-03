The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/gatecli/doc.go:509: wrapped break: // A call whose `--host` or `beam.gate_host` names the farm prints one line for each tier run these rules keep local,
