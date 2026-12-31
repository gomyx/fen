# vemeg

vemeg is a Python utility that inspects geographic coordinates for albers diff issues and returns a precise exit code.

vemeg - albers diff for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vemeg sample.geo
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

It is easy to assume this is solved. It is not: ring winding order matters in GeoJSON RFC 7946, while GeoJSON puts longitude before latitude, the reverse of most maps.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Polygons that cross the antimeridian need special handling.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling.

## Sample output

```
vemeg [pass] point #1: ring winding order matters in GeoJSON RFC 7946
vemeg [repair] point #2: GeoJSON puts longitude before latitude, the reverse of most 
vemeg [note] point #3: degrees-minutes-seconds strings use several symbol conventio
vemeg [repair] point #4: distance on a sphere is not Euclidean; haversine is the usua
vemeg [repair] point #5: WGS84 and web mercator coordinates look alike but are not in
vemeg [note] point #6: polygons that cross the antimeridian need special handling
vemeg [repair] point #7: ring winding order matters in GeoJSON RFC 7946
vemeg [pass] point #8: GeoJSON puts longitude before latitude, the reverse of most 
vemeg [pass] point #9: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
