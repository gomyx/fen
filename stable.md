# camot

camot is a Python utility that inspects email addresses and headers for smtp report issues and returns a precise exit code.

camot - smtp report for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m camot sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N addresss |

## Motivation

The short version: plus addressing (user+tag) is supported by many providers but not all. Also, the local part is case-sensitive by spec but almost never in practice.

## What it catches

- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.
- Internationalized addresses need SMTPUTF8 support end to end.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters.

## Sample output

```
camot [pass] address #1: plus addressing (user+tag) is supported by many providers bu
camot [pass] address #2: the local part is case-sensitive by spec but almost never in
camot [pass] address #3: display names with commas must be quoted
camot [pass] address #4: a valid syntax says nothing about whether the mailbox exists
camot [pass] address #5: internationalized addresses need SMTPUTF8 support end to end
camot [note] address #6: header lines must be folded under 998 characters
camot [pass] address #7: plus addressing (user+tag) is supported by many providers bu
camot [repair] address #8: the local part is case-sensitive by spec but almost never in
camot [note] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
