# cakuh

I wrote cakuh after the third time starttls audit in email addresses and headers broke a release; it is one Python file.

cakuh - starttls audit for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cakuh sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N addresss |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: a valid syntax says nothing about whether the mailbox exists. Also, internationalized addresses need SMTPUTF8 support end to end.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- The local part is case-sensitive by spec but almost never in practice.
- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Header lines must be folded under 998 characters.

## Sample output

```
cakuh [note] address #1: a valid syntax says nothing about whether the mailbox exists
cakuh [note] address #2: internationalized addresses need SMTPUTF8 support end to end
cakuh [note] address #3: plus addressing (user+tag) is supported by many providers bu
cakuh [note] address #4: the local part is case-sensitive by spec but almost never in
cakuh [note] address #5: display names with commas must be quoted
cakuh [pass] address #6: header lines must be folded under 998 characters
cakuh [pass] address #7: a valid syntax says nothing about whether the mailbox exists
cakuh [note] address #8: internationalized addresses need SMTPUTF8 support end to end
cakuh [pass] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
