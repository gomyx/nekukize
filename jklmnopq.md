# mimek

mimek exists because expire listing on DNS records kept going wrong in our scripts.

mimek - expire listing for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Running it

```sh
npx mimek sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL, while a CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/nekukize
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**How big can inputs be?**
Inputs are processed record by record, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
mimek [pass] record #1: TTLs are cached by resolvers, so lowering one takes effect o
mimek [pass] record #2: a CNAME cannot coexist with other records at the same name
mimek [note] record #3: TXT records longer than 255 bytes are split into several str
mimek [repair] record #4: SPF allows at most 10 DNS lookups during evaluation
mimek [pass] record #5: wildcard records do not match names that exist with other ty
mimek [pass] record #6: trailing dots make a name absolute; without one it may be co
mimek [pass] record #7: TTLs are cached by resolvers, so lowering one takes effect o
mimek [note] record #8: a CNAME cannot coexist with other records at the same name
mimek [repair] record #9: TXT records longer than 255 bytes are split into several str
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
