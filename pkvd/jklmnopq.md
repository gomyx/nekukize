# fozoj

fozoj exists because chacha layout on TLS certificates kept going wrong in our scripts.

fozoj - chacha layout for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m fozoj sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. Clock skew on a client makes a fresh certificate look not-yet-valid. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## What it catches

- Wildcards cover exactly one label, not sub-subdomains.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter.

## Sample output

```
fozoj [pass] certificate #1: clock skew on a client makes a fresh certificate look not-ye
fozoj [pass] certificate #2: the subject CN is ignored by modern clients when a SAN exten
fozoj [note] certificate #3: wildcards cover exactly one label, not sub-subdomains
fozoj [note] certificate #4: PEM bundles can hold certificates in any order, but servers 
fozoj [repair] certificate #5: intermediate certificates must be sent by the server; client
fozoj [note] certificate #6: public certificate lifetimes are capped and keep getting sho
fozoj [note] certificate #7: clock skew on a client makes a fresh certificate look not-ye
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
