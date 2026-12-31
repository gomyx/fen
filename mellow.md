# pukef

pukef is a Python utility that inspects geographic coordinates for edge guard issues and returns a precise exit code.

pukef - edge guard for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pukef sample.geo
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
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N points |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: GeoJSON puts longitude before latitude, the reverse of most maps, while distance on a sphere is not Euclidean; haversine is the usual approximation.

## What it catches

- WGS84 and web mercator coordinates look alike but are not interchangeable.
- Ring winding order matters in GeoJSON RFC 7946.
- Degrees-minutes-seconds strings use several symbol conventions.
- Polygons that cross the antimeridian need special handling.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed point by point, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing point get fixed first.

## Notes on geographic coordinates

GeoJSON puts longitude before latitude, the reverse of most maps. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Degrees-minutes-seconds strings use several symbol conventions. Polygons that cross the antimeridian need special handling.

## Sample output

```
pukef [repair] point #1: GeoJSON puts longitude before latitude, the reverse of most 
pukef [repair] point #2: distance on a sphere is not Euclidean; haversine is the usua
pukef [note] point #3: WGS84 and web mercator coordinates look alike but are not in
pukef [repair] point #4: ring winding order matters in GeoJSON RFC 7946
pukef [pass] point #5: degrees-minutes-seconds strings use several symbol conventio
pukef [note] point #6: polygons that cross the antimeridian need special handling
pukef [pass] point #7: GeoJSON puts longitude before latitude, the reverse of most 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
