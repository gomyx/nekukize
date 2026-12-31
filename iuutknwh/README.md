# gisev

gisev checks dates and durations for transition review problems and prints a short, stable report you can diff in CI.

gisev - transition review for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

It is easy to assume this is solved. It is not: ISO 8601 allows week dates and ordinal dates as well as calendar dates, while epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:gomyx/nekukize
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx gisev sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--limit N` | inspect at most N timestamps |
| `--fail-fast` | stop at the first finding |

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year.

## Sample output

```
gisev [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
gisev [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
gisev [repair] timestamp #3: time zone abbreviations like CST are ambiguous across region
gisev [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
gisev [repair] timestamp #5: adding a month to January 31 has no single right answer
gisev [repair] timestamp #6: the IANA time zone database changes several times a year
gisev [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
gisev [pass] timestamp #8: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
