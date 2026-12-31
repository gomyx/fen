# xazos

I wrote xazos after the third time swap watch in geographic coordinates broke a release; it is one Python file.

xazos - swap watch for geographic coordinates, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. WGS84 and web mercator coordinates look alike but are not interchangeable. On top of that, degrees-minutes-seconds strings use several symbol conventions.

## Running it

```sh
python -m xazos sample.geo
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- GeoJSON puts longitude before latitude, the reverse of most maps.
- Polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. GeoJSON puts longitude before latitude, the reverse of most maps. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Sample output

```
xazos [repair] point #1: WGS84 and web mercator coordinates look alike but are not in
xazos [repair] point #2: degrees-minutes-seconds strings use several symbol conventio
xazos [note] point #3: ring winding order matters in GeoJSON RFC 7946
xazos [note] point #4: GeoJSON puts longitude before latitude, the reverse of most 
xazos [repair] point #5: polygons that cross the antimeridian need special handling
xazos [pass] point #6: distance on a sphere is not Euclidean; haversine is the usua
xazos [note] point #7: WGS84 and web mercator coordinates look alike but are not in
xazos [pass] point #8: degrees-minutes-seconds strings use several symbol conventio
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

xazos only handles swap watch for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
