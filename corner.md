# bitup

bitup is a Python utility that inspects email addresses and headers for replyto audit issues and returns a precise exit code.

bitup - replyto audit for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. Display names with commas must be quoted. On top of that, a valid syntax says nothing about whether the mailbox exists.

## Running it

```sh
python -m bitup sample.email
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- Header lines must be folded under 998 characters.
- Internationalized addresses need SMTPUTF8 support end to end.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end. The local part is case-sensitive by spec but almost never in practice.

## Sample output

```
bitup [pass] address #1: display names with commas must be quoted
bitup [note] address #2: a valid syntax says nothing about whether the mailbox exists
bitup [repair] address #3: plus addressing (user+tag) is supported by many providers bu
bitup [pass] address #4: header lines must be folded under 998 characters
bitup [note] address #5: internationalized addresses need SMTPUTF8 support end to end
bitup [note] address #6: the local part is case-sensitive by spec but almost never in
bitup [note] address #7: display names with commas must be quoted
bitup [note] address #8: a valid syntax says nothing about whether the mailbox exists
bitup [pass] address #9: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

bitup only handles replyto audit for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
