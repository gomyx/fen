# gukal

I wrote gukal after the third time isoline count in geographic coordinates broke a release; it is one Python file.

gukal - isoline count for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gukal sample.geo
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
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: ring winding order matters in GeoJSON RFC 7946. Also, degrees-minutes-seconds strings use several symbol conventions.

## What it catches

- Polygons that cross the antimeridian need special handling.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling. GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
gukal [pass] point #1: ring winding order matters in GeoJSON RFC 7946
gukal [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
gukal [note] point #3: polygons that cross the antimeridian need special handling
gukal [repair] point #4: GeoJSON puts longitude before latitude, the reverse of most 
gukal [note] point #5: distance on a sphere is not Euclidean; haversine is the usua
gukal [note] point #6: WGS84 and web mercator coordinates look alike but are not in
gukal [note] point #7: ring winding order matters in GeoJSON RFC 7946
gukal [note] point #8: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
