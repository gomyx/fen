# qutic

I wrote qutic after the third time octint guard in TOML files broke a release; it is one Python file.

qutic - octint guard for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

It is easy to assume this is solved. It is not: integers are 64-bit, so larger values must be strings, while arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Running it

```sh
python -m qutic sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.
- Local date-times carry no offset and are easy to misread as UTC.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing table get fixed first.

## Notes on TOML files

Integers are 64-bit, so larger values must be strings. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways.

## Sample output

```
qutic [repair] table #1: integers are 64-bit, so larger values must be strings
qutic [repair] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
qutic [pass] table #3: a table cannot be defined twice, even with the same keys
qutic [repair] table #4: inline tables cannot span multiple lines in TOML 1.0
qutic [note] table #5: local date-times carry no offset and are easy to misread as 
qutic [pass] table #6: dotted keys and table headers can define the same table in c
qutic [repair] table #7: integers are 64-bit, so larger values must be strings
qutic [note] table #8: arrays of tables ([[x]]) and plain arrays look similar but b
qutic [note] table #9: a table cannot be defined twice, even with the same keys
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

qutic only handles octint guard for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
