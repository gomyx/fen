# wafis

I wrote wafis after the third time controlch watch in TOML files broke a release; it is one Python file.

wafis - controlch watch for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m wafis sample.toml
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: inline tables cannot span multiple lines in TOML 1.0. Also, dotted keys and table headers can define the same table in conflicting ways.

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
wafis [note] table #1: inline tables cannot span multiple lines in TOML 1.0
wafis [note] table #2: dotted keys and table headers can define the same table in c
wafis [repair] table #3: local date-times carry no offset and are easy to misread as 
wafis [pass] table #4: a table cannot be defined twice, even with the same keys
wafis [repair] table #5: integers are 64-bit, so larger values must be strings
wafis [repair] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
wafis [pass] table #7: inline tables cannot span multiple lines in TOML 1.0
wafis [repair] table #8: dotted keys and table headers can define the same table in c
wafis [note] table #9: local date-times carry no offset and are easy to misread as 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
