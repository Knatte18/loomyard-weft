<!-- This is how a session that ran one lens reviewer per lens keeps their reports:
     it writes nothing while any of them is outstanding, and saves each report before it judges.
     The twill directive, burler's fix self-check and burler's fanned cluster rules include it with no pipeline, after their own spawn and wait steps.
     Its marker {{.fan_member}} is the word for one reviewer, such as a fork or a subagent.
     That marker, {{.lens_report_path}} and {{.lens_report_spec_path}} are filled from the includer's values.
     It declares no engine block.
lym-stencil: sha256=95a041cff07ef5ccb9747ea7ce71681446c7a66638c55c427475d4a6f99c6ff8 build=47abf96d228305f5459b16602b6a8fa83878b4c5 time=2026-12-18T13:19:14Z -->

Write and edit nothing while any {{.fan_member}} is outstanding, whatever an early report says: judge only once the last {{.fan_member}} has returned, with every finding in view.
Once the last {{.fan_member}} has returned, and before you judge, save each {{.fan_member}}'s final message verbatim to `{{.lens_report_path}}`, with its lens name for `<lens>`, in the format `{{.lens_report_spec_path}}` defines; a {{.fan_member}} that returned no report gets its file too.
