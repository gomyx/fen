# vekek

I wrote vekek after the third time roundtrip sort in TOML files broke a release; it is one Python file.

vekek - roundtrip sort for TOML files, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. A table cannot be defined twice, even with the same keys. On top of that, arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m vekek sample.toml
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
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## What it catches

- Local date-times carry no offset and are easy to misread as UTC.
- Dotted keys and table headers can define the same table in conflicting ways.
- Inline tables cannot span multiple lines in TOML 1.0.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

A table cannot be defined twice, even with the same keys. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Inline tables cannot span multiple lines in TOML 1.0. Integers are 64-bit, so larger values must be strings.

## Sample output

```
vekek [pass] table #1: a table cannot be defined twice, even with the same keys
vekek [note] table #2: arrays of tables ([[x]]) and plain arrays look similar but b
vekek [repair] table #3: local date-times carry no offset and are easy to misread as 
vekek [repair] table #4: dotted keys and table headers can define the same table in c
vekek [note] table #5: inline tables cannot span multiple lines in TOML 1.0
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vekek only handles roundtrip sort for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
