# pifaw

I wrote pifaw after the third time cct score in color values broke a release; it is one Python file.

pifaw - cct score for color values, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m pifaw sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: WCAG contrast uses relative luminance, not perceived lightness, while HSL lightness is not perceptually uniform; OKLCH is closer.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
pifaw [repair] color #1: WCAG contrast uses relative luminance, not perceived lightne
pifaw [repair] color #2: HSL lightness is not perceptually uniform; OKLCH is closer
pifaw [repair] color #3: alpha may be written as 0-1 or as a percentage
pifaw [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
pifaw [note] color #5: hex colors come in 3, 4, 6 and 8 digit forms
pifaw [repair] color #6: named CSS colors differ slightly from X11 names with the sam
pifaw [pass] color #7: WCAG contrast uses relative luminance, not perceived lightne
pifaw [pass] color #8: HSL lightness is not perceptually uniform; OKLCH is closer
pifaw [pass] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

pifaw only handles cct score for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
