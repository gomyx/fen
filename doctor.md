# riwig

I wrote riwig after the third time geodesic report in geographic coordinates broke a release; it is one Python file.

riwig - geodesic report for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m riwig sample.geo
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
| `-` | read from stdin |
| `--limit N` | inspect at most N points |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Ring winding order matters in GeoJSON RFC 7946. On top of that, GeoJSON puts longitude before latitude, the reverse of most maps.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- Polygons that cross the antimeridian need special handling.
- Degrees-minutes-seconds strings use several symbol conventions.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. WGS84 and web mercator coordinates look alike but are not interchangeable. Distance on a sphere is not Euclidean; haversine is the usual approximation. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
riwig [repair] point #1: ring winding order matters in GeoJSON RFC 7946
riwig [pass] point #2: GeoJSON puts longitude before latitude, the reverse of most 
riwig [repair] point #3: WGS84 and web mercator coordinates look alike but are not in
riwig [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
riwig [pass] point #5: polygons that cross the antimeridian need special handling
riwig [note] point #6: degrees-minutes-seconds strings use several symbol conventio
riwig [note] point #7: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
