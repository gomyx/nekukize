# hofam

hofam checks Dockerfiles for mount tally problems and prints a short, stable report you can diff in CI.

hofam - mount tally for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Running it

```sh
python -m hofam sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: a .dockerignore file controls what reaches the build context, while shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- ADD auto-extracts local tar archives while COPY does not.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines.

## Sample output

```
hofam [pass] instruction #1: a .dockerignore file controls what reaches the build context
hofam [note] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
hofam [note] instruction #3: the latest tag is mutable and breaks reproducible builds
hofam [note] instruction #4: each RUN line creates a layer, so cleanup in a later line do
hofam [pass] instruction #5: ADD auto-extracts local tar archives while COPY does not
hofam [note] instruction #6: build arguments declared before FROM are only visible to FRO
hofam [pass] instruction #7: a .dockerignore file controls what reaches the build context
hofam [pass] instruction #8: shell-form CMD runs under /bin/sh -c and does not receive si
hofam [note] instruction #9: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
