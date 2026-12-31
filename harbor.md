# jenoj

I wrote jenoj after the third time mailbomb sort in email addresses and headers broke a release; it is one Python file.

jenoj - mailbomb sort for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Running it

```sh
python -m jenoj sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: plus addressing (user+tag) is supported by many providers but not all, while display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- The local part is case-sensitive by spec but almost never in practice.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed addresss are flagged, not repaired.

## Questions

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Plus addressing (user+tag) is supported by many providers but not all. Display names with commas must be quoted. The local part is case-sensitive by spec but almost never in practice. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
jenoj [repair] address #1: plus addressing (user+tag) is supported by many providers bu
jenoj [repair] address #2: display names with commas must be quoted
jenoj [note] address #3: the local part is case-sensitive by spec but almost never in
jenoj [repair] address #4: a valid syntax says nothing about whether the mailbox exists
jenoj [repair] address #5: header lines must be folded under 998 characters
jenoj [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
jenoj [pass] address #7: plus addressing (user+tag) is supported by many providers bu
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

jenoj only handles mailbomb sort for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
