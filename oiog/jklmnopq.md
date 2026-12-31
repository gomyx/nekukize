# dajim

dajim is a TypeScript utility that inspects dates and durations for sunday lineage issues and returns a precise exit code.

dajim - sunday lineage for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while adding a month to January 31 has no single right answer.

## Running it

```sh
npx dajim sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/nekukize
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
dajim [pass] timestamp #1: leap seconds exist in UTC but most systems ignore them
dajim [repair] timestamp #2: adding a month to January 31 has no single right answer
dajim [repair] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
dajim [note] timestamp #4: time zone abbreviations like CST are ambiguous across region
dajim [repair] timestamp #5: the IANA time zone database changes several times a year
dajim [pass] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
dajim [repair] timestamp #7: leap seconds exist in UTC but most systems ignore them
dajim [pass] timestamp #8: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

dajim only handles sunday lineage for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
