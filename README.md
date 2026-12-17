# porok

A tiny Python checker: array lint for INI and config files, readable in one sitting.

Array lint checks for INI and config files (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about array lint
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/porok/releases) and [wiki](https://github.com/tahuq/porok/wiki)

## Quick start

```sh
python -m porok sample.ini
```

From code:

```python
from main import run

code = run(["--apply", "sample.ini"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: section names may or may not be case-sensitive; and separately, inline comments after a value are part of the value for some parsers.

## Setup

```sh
pip install git+https://github.com/tahuq/porok
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- There is no INI standard; every parser picks its own comment and escape rules.
- Line continuation with leading whitespace is a Python configparser feature.
- Keys outside any section are accepted by some parsers and rejected by others.

## Command-line options

| Option | Effect |
|---|---|
| `--from-stdin` | take input on standard input |
| `--stop` | halt after the first failing check |
| `--apply` | write fixes to a new file |
| `--json` | emit a JSON array of findings |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Large inputs?**
It reads settings incrementally, so memory use stays low.


## Reporting issues

Open an issue with the smallest setting that shows the problem.

## Reference

Section names may or may not be case-sensitive. Inline comments after a value are part of the value for some parsers. There is no INI standard; every parser picks its own comment and escape rules. Line continuation with leading whitespace is a Python configparser feature. Keys outside any section are accepted by some parsers and rejected by others. Repeated keys either override, append or raise, depending on the library.

## Example run

```
[OK] porok setting=1 section names may or may not be case-sensitive
[FIXABLE] porok setting=2 inline comments after a value are part of the value for some
[FIXABLE] porok setting=3 there is no INI standard; every parser picks its own comment
[FIXABLE] porok setting=4 line continuation with leading whitespace is a Python config
[FIXABLE] porok setting=5 keys outside any section are accepted by some parsers and re
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
