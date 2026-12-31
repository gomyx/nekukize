# toqar

toqar is a Python utility that inspects TLS certificates for pinning glance issues and returns a precise exit code.

toqar - pinning glance for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

It is easy to assume this is solved. It is not: clock skew on a client makes a fresh certificate look not-yet-valid, while intermediate certificates must be sent by the server; clients rarely fetch them.

## Running it

```sh
python -m toqar sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Wildcards cover exactly one label, not sub-subdomains.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Clock skew on a client makes a fresh certificate look not-yet-valid. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. PEM bundles can hold certificates in any order, but servers expect leaf first. Wildcards cover exactly one label, not sub-subdomains. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
toqar [note] certificate #1: clock skew on a client makes a fresh certificate look not-ye
toqar [note] certificate #2: intermediate certificates must be sent by the server; client
toqar [pass] certificate #3: public certificate lifetimes are capped and keep getting sho
toqar [pass] certificate #4: PEM bundles can hold certificates in any order, but servers 
toqar [pass] certificate #5: wildcards cover exactly one label, not sub-subdomains
toqar [note] certificate #6: the subject CN is ignored by modern clients when a SAN exten
toqar [repair] certificate #7: clock skew on a client makes a fresh certificate look not-ye
toqar [repair] certificate #8: intermediate certificates must be sent by the server; client
toqar [pass] certificate #9: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
