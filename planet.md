# zokox

I wrote zokox after the third time posterize guard in color values broke a release; it is one Python file.

zokox - posterize guard for color values, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zokox sample.color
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
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, WCAG contrast uses relative luminance, not perceived lightness.

## What it catches

- Alpha may be written as 0-1 or as a percentage.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Named CSS colors differ slightly from X11 names with the same spelling.
- SRGB values are gamma-encoded, so averaging them darkens the result.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness. Alpha may be written as 0-1 or as a percentage. Hex colors come in 3, 4, 6 and 8 digit forms. Named CSS colors differ slightly from X11 names with the same spelling. SRGB values are gamma-encoded, so averaging them darkens the result.

## Sample output

```
zokox [note] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
zokox [repair] color #2: WCAG contrast uses relative luminance, not perceived lightne
zokox [note] color #3: alpha may be written as 0-1 or as a percentage
zokox [pass] color #4: hex colors come in 3, 4, 6 and 8 digit forms
zokox [pass] color #5: named CSS colors differ slightly from X11 names with the sam
zokox [pass] color #6: sRGB values are gamma-encoded, so averaging them darkens the
zokox [pass] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
zokox [pass] color #8: WCAG contrast uses relative luminance, not perceived lightne
zokox [repair] color #9: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
