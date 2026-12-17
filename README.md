# robij-crc-scan-tool

Lint-style crc scan checks for archives, implemented in Python with zero dependencies.

Crc scan checks for archives (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about crc scan
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/robij-crc-scan-tool/releases) and [wiki](https://github.com/tahuq/robij-crc-scan-tool/wiki)

## The problem

What goes wrong in practice: ZIP file names have no fixed encoding unless the UTF-8 flag is set; and separately, the central directory at the end of a zip is the authoritative index.

## Setup

```sh
pip install git+https://github.com/tahuq/robij-crc-scan-tool
```

Zero dependencies; requires Python 3.10 or newer.

## Quick start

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

## Checks

- Timestamps in zip have two-second resolution and no time zone.
- A small archive can expand to a huge size (decompression bombs).
- Entries with ../ in the name can write outside the target directory (zip slip).
- Tar stores Unix permissions and owners that zip usually does not.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**CI friendly?**
Yes; exit status plus optional JSON.

**Same input, same output?**
Yes, byte for byte.


## Not supported

Regional variants are recognised but not normalised.

## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

ZIP file names have no fixed encoding unless the UTF-8 flag is set. The central directory at the end of a zip is the authoritative index. Timestamps in zip have two-second resolution and no time zone. A small archive can expand to a huge size (decompression bombs). Entries with ../ in the name can write outside the target directory (zip slip). Tar stores Unix permissions and owners that zip usually does not.

## Example run

```
[WARN] robij-crc-scan-tool entry=1 ZIP file names have no fixed encoding unless the UTF-8 flag 
[WARN] robij-crc-scan-tool entry=2 the central directory at the end of a zip is the authoritati
[WARN] robij-crc-scan-tool entry=3 timestamps in zip have two-second resolution and no time zon
[WARN] robij-crc-scan-tool entry=4 a small archive can expand to a huge size (decompression bom
[FIXABLE] robij-crc-scan-tool entry=5 entries with ../ in the name can write outside the target di
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Fails closed; options open it up. Stable ordering of results. Everything is a command-line option.

## Releases

- 0.1.0 published as a GitHub release.
