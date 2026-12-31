# degil

degil checks geographic coordinates for srid hotspot problems and prints a short, stable report you can diff in CI.

degil - srid hotspot for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m degil sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. GeoJSON puts longitude before latitude, the reverse of most maps. On top of that, ring winding order matters in GeoJSON RFC 7946.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Polygons that cross the antimeridian need special handling.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling.

## Sample output

```
degil [note] point #1: GeoJSON puts longitude before latitude, the reverse of most 
degil [repair] point #2: ring winding order matters in GeoJSON RFC 7946
degil [repair] point #3: distance on a sphere is not Euclidean; haversine is the usua
degil [pass] point #4: degrees-minutes-seconds strings use several symbol conventio
degil [pass] point #5: WGS84 and web mercator coordinates look alike but are not in
degil [pass] point #6: polygons that cross the antimeridian need special handling
degil [note] point #7: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

degil only handles srid hotspot for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
