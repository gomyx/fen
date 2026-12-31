# jipot

jipot is a Python utility that inspects color values for sepia sort issues and returns a precise exit code.

jipot - sepia sort for color values, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jipot sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Motivation

It is easy to assume this is solved. It is not: sRGB values are gamma-encoded, so averaging them darkens the result, while hex colors come in 3, 4, 6 and 8 digit forms.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- WCAG contrast uses relative luminance, not perceived lightness.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on color values

SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. WCAG contrast uses relative luminance, not perceived lightness. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling.

## Sample output

```
jipot [note] color #1: sRGB values are gamma-encoded, so averaging them darkens the
jipot [pass] color #2: hex colors come in 3, 4, 6 and 8 digit forms
jipot [repair] color #3: alpha may be written as 0-1 or as a percentage
jipot [pass] color #4: WCAG contrast uses relative luminance, not perceived lightne
jipot [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
jipot [pass] color #6: named CSS colors differ slightly from X11 names with the sam
jipot [pass] color #7: sRGB values are gamma-encoded, so averaging them darkens the
jipot [note] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
