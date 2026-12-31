# kenob

kenob checks dates and durations for recur layout problems and prints a short, stable report you can diff in CI.

kenob - recur layout for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

It is easy to assume this is solved. It is not: adding a month to January 31 has no single right answer, while the IANA time zone database changes several times a year.

## Running it

```sh
npx kenob sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Time zone abbreviations like CST are ambiguous across regions.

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
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
kenob [note] timestamp #1: adding a month to January 31 has no single right answer
kenob [repair] timestamp #2: the IANA time zone database changes several times a year
kenob [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
kenob [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
kenob [note] timestamp #5: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

kenob only handles recur layout for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Scope

kenob only handles recur layout for dates and durations. Anything else is left to other tools.
