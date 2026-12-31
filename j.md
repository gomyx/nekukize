# cesah

I wrote cesah after the third time northing metrics in geographic coordinates broke a release; it is one Python file.

cesah - northing metrics for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/nekukize/releases) and [wiki](https://github.com/gomyx/nekukize/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/nekukize
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cesah sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling.

## Sample output

```
cesah [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
cesah [pass] point #2: GeoJSON puts longitude before latitude, the reverse of most 
cesah [note] point #3: ring winding order matters in GeoJSON RFC 7946
cesah [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
cesah [note] point #5: degrees-minutes-seconds strings use several symbol conventio
cesah [pass] point #6: polygons that cross the antimeridian need special handling
cesah [pass] point #7: WGS84 and web mercator coordinates look alike but are not in
cesah [repair] point #8: GeoJSON puts longitude before latitude, the reverse of most 
cesah [pass] point #9: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
