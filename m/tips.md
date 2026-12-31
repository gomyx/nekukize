# genox

genox exists because curve roster on TLS certificates kept going wrong in our scripts.

genox - curve roster for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, clock skew on a client makes a fresh certificate look not-yet-valid.

## Running it

```sh
python -m genox sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The subject CN is ignored by modern clients when a SAN extension is present.
- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- Wildcards cover exactly one label, not sub-subdomains.

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Clock skew on a client makes a fresh certificate look not-yet-valid. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
genox [note] certificate #1: intermediate certificates must be sent by the server; client
genox [pass] certificate #2: clock skew on a client makes a fresh certificate look not-ye
genox [pass] certificate #3: the subject CN is ignored by modern clients when a SAN exten
genox [pass] certificate #4: PEM bundles can hold certificates in any order, but servers 
genox [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
genox [repair] certificate #6: wildcards cover exactly one label, not sub-subdomains
genox [pass] certificate #7: intermediate certificates must be sent by the server; client
genox [note] certificate #8: clock skew on a client makes a fresh certificate look not-ye
genox [repair] certificate #9: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
