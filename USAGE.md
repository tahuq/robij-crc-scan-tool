# Using robij-crc-scan-tool

This usage guide shows how to run robij-crc-scan-tool on archives, from a one-off crc scan check to a step in a CI job.

```sh
python -m robij-crc-scan-tool sample.zip
```

From code:

```python
from main import run

code = run(["--stop", "sample.zip"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## Command-line options

| Option | Effect |
|---|---|
| `--stop` | halt after the first failing check |
| `--from-stdin` | take input on standard input |
| `--no-output` | only the exit status matters |
