# hasej

hasej validates file paths for unc map and reports problems in a stable, sortable format.

Unc map checks for file paths (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about unc map
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/hasej/releases) and [wiki](https://github.com/tahuq/hasej/wiki)

## Quick start

```sh
python -m hasej sample.path
```

From code:

```python
from main import run

code = run(["--stop", "sample.path"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: Windows accepts both slashes but some APIs only one; and separately, case-insensitive file systems make Readme.md and README.md collide.

## Setup

```sh
pip install git+https://github.com/tahuq/hasej
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Symlinks can make two different paths point to one file.
- Path length limits differ between systems and APIs.
- Reserved names like CON and NUL cannot be files on Windows.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N paths |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.


## Reporting issues

Pull requests should add a test that fails before the fix.

## Reference

Windows accepts both slashes but some APIs only one. Case-insensitive file systems make Readme.md and README.md collide. Symlinks can make two different paths point to one file. Path length limits differ between systems and APIs. Reserved names like CON and NUL cannot be files on Windows. Unicode file names may be stored in NFC or NFD depending on the OS.

## Example run

```
[OK] hasej path=1 Windows accepts both slashes but some APIs only one
[WARN] hasej path=2 case-insensitive file systems make Readme.md and README.md c
[WARN] hasej path=3 symlinks can make two different paths point to one file
[OK] hasej path=4 path length limits differ between systems and APIs
[WARN] hasej path=5 reserved names like CON and NUL cannot be files on Windows
[OK] hasej path=6 Unicode file names may be stored in NFC or NFD depending on 
[FIXABLE] hasej path=7 Windows accepts both slashes but some APIs only one
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Everything is a command-line option. Stable ordering of results. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
