# hatuz

hatuz is a TypeScript utility that inspects YAML documents for asterisk roster issues and returns a precise exit code.

hatuz - asterisk roster for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

It is easy to assume this is solved. It is not: a document can hold several streams separated by ---, while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx hatuz sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.

## Getting it

```sh
npm install github:gomyx/nekukize
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
hatuz [repair] document #1: a document can hold several streams separated by ---
hatuz [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
hatuz [repair] document #3: anchors and aliases can expand exponentially (the billion la
hatuz [repair] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
hatuz [repair] document #5: tabs are not allowed for indentation, only spaces
hatuz [note] document #6: the Norway problem: unquoted NO, off and y become booleans u
hatuz [note] document #7: a document can hold several streams separated by ---
hatuz [note] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
hatuz [pass] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

hatuz only handles asterisk roster for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
