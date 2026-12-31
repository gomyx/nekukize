# bihun

bihun is a Python utility that inspects URLs for template assay issues and returns a precise exit code.

bihun - template assay for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Running it

```sh
python -m bihun sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: percent-encoding is case-insensitive in hex digits but many tools compare bytes. Also, the WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.
- Default ports (80, 443) are usually dropped in canonical form.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Default ports (80, 443) are usually dropped in canonical form.

## Sample output

```
bihun [pass] URL #1: percent-encoding is case-insensitive in hex digits but many 
bihun [pass] URL #2: the WHATWG URL standard and RFC 3986 parse some inputs diffe
bihun [repair] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
bihun [repair] URL #4: internationalized domain names are compared in punycode form
bihun [repair] URL #5: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

bihun only handles template assay for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
