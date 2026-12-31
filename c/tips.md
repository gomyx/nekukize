# sekam

sekam is a TypeScript utility that inspects dates and durations for timer layout issues and returns a precise exit code.

sekam - timer layout for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

Background. Time zone abbreviations like CST are ambiguous across regions. On top of that, ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Running it

```sh
npx sekam sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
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
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
sekam [pass] timestamp #1: time zone abbreviations like CST are ambiguous across region
sekam [repair] timestamp #2: ISO 8601 allows week dates and ordinal dates as well as cale
sekam [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
sekam [pass] timestamp #4: adding a month to January 31 has no single right answer
sekam [pass] timestamp #5: the IANA time zone database changes several times a year
sekam [pass] timestamp #6: leap seconds exist in UTC but most systems ignore them
sekam [repair] timestamp #7: time zone abbreviations like CST are ambiguous across region
sekam [pass] timestamp #8: ISO 8601 allows week dates and ordinal dates as well as cale
sekam [repair] timestamp #9: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

sekam only handles timer layout for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
