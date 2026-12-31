# buler

buler checks version strings for lte coverage problems and prints a short, stable report you can diff in CI.

buler - lte coverage for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

The short version: caret ranges treat 0.x versions differently from 1.x and above. Also, numeric pre-release identifiers compare numerically, others lexically.

## Getting it

```sh
npm install github:gomyx/nekukize
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx buler sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- A leading v is common in tags but not part of the semver grammar.
- Leading zeros in numeric fields are invalid.
- Build metadata after + is ignored for precedence.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on version strings

Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Leading zeros in numeric fields are invalid. Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version.

## Sample output

```
buler [note] version #1: caret ranges treat 0.x versions differently from 1.x and abo
buler [repair] version #2: numeric pre-release identifiers compare numerically, others 
buler [pass] version #3: a leading v is common in tags but not part of the semver gra
buler [note] version #4: leading zeros in numeric fields are invalid
buler [pass] version #5: build metadata after + is ignored for precedence
buler [repair] version #6: pre-release versions sort before the release with the same c
buler [repair] version #7: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

buler only handles lte coverage for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
