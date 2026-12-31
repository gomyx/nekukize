# zemal

zemal is a Python utility that inspects email addresses and headers for smarthost sample issues and returns a precise exit code.

zemal - smarthost sample for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zemal sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: a valid syntax says nothing about whether the mailbox exists, while the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.
- Display names with commas must be quoted.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. Display names with commas must be quoted.

## Sample output

```
zemal [repair] address #1: a valid syntax says nothing about whether the mailbox exists
zemal [note] address #2: the local part is case-sensitive by spec but almost never in
zemal [repair] address #3: plus addressing (user+tag) is supported by many providers bu
zemal [note] address #4: internationalized addresses need SMTPUTF8 support end to end
zemal [pass] address #5: header lines must be folded under 998 characters
zemal [pass] address #6: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zemal only handles smarthost sample for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
