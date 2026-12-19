# Fixing code review round 1: re-rendering the settings golden

`lym gate test ... -- -update` chose the farm host, passed, and left the local `settings-golden.json` unchanged.
Nothing in its output says that files a test writes stay on the farm; `--host local` wrote the golden.
