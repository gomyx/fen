# pilek

pilek is a Python utility that inspects email addresses and headers for footer count issues and returns a precise exit code.

pilek - footer count for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, internationalized addresses need SMTPUTF8 support end to end.

## Running it

```sh
python -m pilek sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Internationalized addresses need SMTPUTF8 support end to end. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters.

## Sample output

```
pilek [note] address #1: the local part is case-sensitive by spec but almost never in
pilek [repair] address #2: internationalized addresses need SMTPUTF8 support end to end
pilek [pass] address #3: display names with commas must be quoted
pilek [repair] address #4: plus addressing (user+tag) is supported by many providers bu
pilek [repair] address #5: a valid syntax says nothing about whether the mailbox exists
pilek [repair] address #6: header lines must be folded under 998 characters
pilek [note] address #7: the local part is case-sensitive by spec but almost never in
pilek [pass] address #8: internationalized addresses need SMTPUTF8 support end to end
pilek [pass] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

pilek only handles footer count for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
