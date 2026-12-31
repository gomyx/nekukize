# quhev

quhev checks geographic coordinates for isoline review problems and prints a short, stable report you can diff in CI.

quhev - isoline review for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, WGS84 and web mercator coordinates look alike but are not interchangeable.

## Running it

```sh
python -m quhev sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.
- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
quhev [pass] point #1: ring winding order matters in GeoJSON RFC 7946
quhev [pass] point #2: WGS84 and web mercator coordinates look alike but are not in
quhev [repair] point #3: distance on a sphere is not Euclidean; haversine is the usua
quhev [note] point #4: degrees-minutes-seconds strings use several symbol conventio
quhev [note] point #5: polygons that cross the antimeridian need special handling
quhev [pass] point #6: GeoJSON puts longitude before latitude, the reverse of most 
quhev [note] point #7: ring winding order matters in GeoJSON RFC 7946
quhev [pass] point #8: WGS84 and web mercator coordinates look alike but are not in
quhev [note] point #9: distance on a sphere is not Euclidean; haversine is the usua
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

quhev only handles isoline review for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
