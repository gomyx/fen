# johis

johis is a Python utility that inspects TOML files for utc summary issues and returns a precise exit code.

johis - utc summary for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. Local date-times carry no offset and are easy to misread as UTC. On top of that, a table cannot be defined twice, even with the same keys.

## Running it

```sh
python -m johis sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Local date-times carry no offset and are easy to misread as UTC. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
johis [pass] table #1: local date-times carry no offset and are easy to misread as 
johis [pass] table #2: a table cannot be defined twice, even with the same keys
johis [repair] table #3: integers are 64-bit, so larger values must be strings
johis [repair] table #4: dotted keys and table headers can define the same table in c
johis [repair] table #5: inline tables cannot span multiple lines in TOML 1.0
johis [pass] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
johis [note] table #7: local date-times carry no offset and are easy to misread as 
johis [note] table #8: a table cannot be defined twice, even with the same keys
johis [repair] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

johis only handles utc summary for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
