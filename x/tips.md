# vikuq

vikuq checks email addresses and headers for mbox health problems and prints a short, stable report you can diff in CI.

vikuq - mbox health for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vikuq sample.email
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
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N addresss |

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
vikuq [note] address #1: plus addressing (user+tag) is supported by many providers bu
vikuq [note] address #2: a valid syntax says nothing about whether the mailbox exists
vikuq [repair] address #3: internationalized addresses need SMTPUTF8 support end to end
vikuq [repair] address #4: display names with commas must be quoted
vikuq [repair] address #5: header lines must be folded under 998 characters
vikuq [repair] address #6: the local part is case-sensitive by spec but almost never in
vikuq [note] address #7: plus addressing (user+tag) is supported by many providers bu
vikuq [note] address #8: a valid syntax says nothing about whether the mailbox exists
vikuq [pass] address #9: internationalized addresses need SMTPUTF8 support end to end
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
