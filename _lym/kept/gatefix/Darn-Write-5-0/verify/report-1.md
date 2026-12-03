The round added comment lines that wrap at a fixed column or reach 120 characters, so no test ran. Break each wrapped comment at sentence boundaries, one sentence per line, and split each over-long line at a clause boundary or rewrite it as shorter sentences:

internal/hubevents/configchange.go:15: wrapped break: // The machine and local layers are never committed, so their events carry no value,
internal/hubevents/doc.go:33: wrapped break: // An event of the machine or local layer names the key and layer but no value,
