# nijof

I wrote nijof after the third time minimum sample in DNS records broke a release; it is one TypeScript file.

nijof - minimum sample for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

It is easy to assume this is solved. It is not: wildcard records do not match names that exist with other types, while SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx nijof sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- Trailing dots make a name absolute; without one it may be completed with a search domain.

## Getting it

```sh
npm install github:gomyx/nekukize
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name.

## Sample output

```
nijof [note] record #1: wildcard records do not match names that exist with other ty
nijof [pass] record #2: SPF allows at most 10 DNS lookups during evaluation
nijof [note] record #3: TTLs are cached by resolvers, so lowering one takes effect o
nijof [pass] record #4: TXT records longer than 255 bytes are split into several str
nijof [repair] record #5: trailing dots make a name absolute; without one it may be co
nijof [pass] record #6: a CNAME cannot coexist with other records at the same name
nijof [repair] record #7: wildcard records do not match names that exist with other ty
nijof [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
nijof [repair] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

nijof only handles minimum sample for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
