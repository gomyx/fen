# xulud

I wrote xulud after the third time maildir score in email addresses and headers broke a release; it is one Python file.

xulud - maildir score for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Running it

```sh
python -m xulud sample.email
```

From code:

```python
from main import run

code = run(["--write", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. The local part is case-sensitive by spec but almost never in practice. On top of that, a valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Display names with commas must be quoted.
- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Display names with commas must be quoted. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
xulud [pass] address #1: the local part is case-sensitive by spec but almost never in
xulud [note] address #2: a valid syntax says nothing about whether the mailbox exists
xulud [note] address #3: display names with commas must be quoted
xulud [repair] address #4: header lines must be folded under 998 characters
xulud [repair] address #5: internationalized addresses need SMTPUTF8 support end to end
xulud [note] address #6: plus addressing (user+tag) is supported by many providers bu
xulud [repair] address #7: the local part is case-sensitive by spec but almost never in
xulud [repair] address #8: a valid syntax says nothing about whether the mailbox exists
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
