# Using tadof-json-guard

This usage guide shows how to run tadof-json-guard on log files, from a one-off json guard check to a step in a CI job.

```sh
python -m tadof-json-guard input.log
```

Or from code:

```python
from main import run

status = run(["--strict", "data.log"])
print(status)
```

Exit status is 0 when every line passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--report json` | print findings as one JSON object per line |
| `--max N` | stop after N lines |
