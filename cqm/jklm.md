# rerej

rerej is a Python utility that inspects Dockerfiles for capadd review issues and returns a precise exit code.

rerej - capadd review for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rerej sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, a .dockerignore file controls what reaches the build context.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
rerej [note] instruction #1: the latest tag is mutable and breaks reproducible builds
rerej [note] instruction #2: a .dockerignore file controls what reaches the build context
rerej [repair] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
rerej [pass] instruction #4: ADD auto-extracts local tar archives while COPY does not
rerej [pass] instruction #5: build arguments declared before FROM are only visible to FRO
rerej [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
rerej [pass] instruction #7: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
