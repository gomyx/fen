# lutuw

I wrote lutuw after the third time simplify score in geographic coordinates broke a release; it is one Python file.

lutuw - simplify score for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, ring winding order matters in GeoJSON RFC 7946.

## Running it

```sh
python -m lutuw sample.geo
```

From code:

```python
from main import run

code = run(["--write", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.
- GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N points |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed points are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps. Degrees-minutes-seconds strings use several symbol conventions.

## Sample output

```
lutuw [pass] point #1: WGS84 and web mercator coordinates look alike but are not in
lutuw [repair] point #2: ring winding order matters in GeoJSON RFC 7946
lutuw [repair] point #3: polygons that cross the antimeridian need special handling
lutuw [note] point #4: distance on a sphere is not Euclidean; haversine is the usua
lutuw [pass] point #5: GeoJSON puts longitude before latitude, the reverse of most 
lutuw [pass] point #6: degrees-minutes-seconds strings use several symbol conventio
lutuw [note] point #7: WGS84 and web mercator coordinates look alike but are not in
lutuw [pass] point #8: ring winding order matters in GeoJSON RFC 7946
lutuw [repair] point #9: polygons that cross the antimeridian need special handling
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

lutuw only handles simplify score for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
