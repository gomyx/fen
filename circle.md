# jotum

I wrote jotum after the third time shade guard in color values broke a release; it is one Python file.

jotum - shade guard for color values, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m jotum sample.color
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
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N colors |

## Motivation

Background. Named CSS colors differ slightly from X11 names with the same spelling. On top of that, hex colors come in 3, 4, 6 and 8 digit forms.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- Alpha may be written as 0-1 or as a percentage.
- HSL lightness is not perceptually uniform; OKLCH is closer.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Named CSS colors differ slightly from X11 names with the same spelling. Hex colors come in 3, 4, 6 and 8 digit forms. SRGB values are gamma-encoded, so averaging them darkens the result. Alpha may be written as 0-1 or as a percentage. HSL lightness is not perceptually uniform; OKLCH is closer. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
jotum [note] color #1: named CSS colors differ slightly from X11 names with the sam
jotum [repair] color #2: hex colors come in 3, 4, 6 and 8 digit forms
jotum [repair] color #3: sRGB values are gamma-encoded, so averaging them darkens the
jotum [repair] color #4: alpha may be written as 0-1 or as a percentage
jotum [pass] color #5: HSL lightness is not perceptually uniform; OKLCH is closer
jotum [pass] color #6: WCAG contrast uses relative luminance, not perceived lightne
jotum [repair] color #7: named CSS colors differ slightly from X11 names with the sam
jotum [pass] color #8: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

jotum only handles shade guard for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
