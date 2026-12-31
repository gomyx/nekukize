# xijel

xijel is a TypeScript utility that inspects version strings for majorbump scorecard issues and returns a precise exit code.

xijel - majorbump scorecard for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Running it

```sh
npx xijel sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: pre-release versions sort before the release with the same core version. Also, build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/nekukize
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Caret ranges treat 0.x versions differently from 1.x and above.
- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed versions are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Numeric pre-release identifiers compare numerically, others lexically. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid.

## Sample output

```
xijel [repair] version #1: pre-release versions sort before the release with the same c
xijel [repair] version #2: build metadata after + is ignored for precedence
xijel [repair] version #3: numeric pre-release identifiers compare numerically, others 
xijel [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
xijel [pass] version #5: a leading v is common in tags but not part of the semver gra
xijel [repair] version #6: leading zeros in numeric fields are invalid
xijel [pass] version #7: pre-release versions sort before the release with the same c
xijel [pass] version #8: build metadata after + is ignored for precedence
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

xijel only handles majorbump scorecard for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
