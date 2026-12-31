# jivaf

I wrote jivaf after the third time pole sanity in geographic coordinates broke a release; it is one Python file.

jivaf - pole sanity for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Motivation

It is easy to assume this is solved. It is not: degrees-minutes-seconds strings use several symbol conventions, while polygons that cross the antimeridian need special handling.

## Running it

```sh
python -m jivaf sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- GeoJSON puts longitude before latitude, the reverse of most maps.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N points |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
jivaf [pass] point #1: degrees-minutes-seconds strings use several symbol conventio
jivaf [repair] point #2: polygons that cross the antimeridian need special handling
jivaf [pass] point #3: GeoJSON puts longitude before latitude, the reverse of most 
jivaf [pass] point #4: ring winding order matters in GeoJSON RFC 7946
jivaf [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
jivaf [repair] point #6: WGS84 and web mercator coordinates look alike but are not in
jivaf [pass] point #7: degrees-minutes-seconds strings use several symbol conventio
jivaf [repair] point #8: polygons that cross the antimeridian need special handling
jivaf [repair] point #9: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

jivaf only handles pole sanity for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
