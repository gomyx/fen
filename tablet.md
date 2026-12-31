# tegaq

tegaq is a Python utility that inspects email addresses and headers for starttls count issues and returns a precise exit code.

tegaq - starttls count for email addresses and headers, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m tegaq sample.email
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
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N addresss |

## Motivation

The short version: display names with commas must be quoted. Also, a valid syntax says nothing about whether the mailbox exists.

## What it catches

- Internationalized addresses need SMTPUTF8 support end to end.
- Header lines must be folded under 998 characters.
- The local part is case-sensitive by spec but almost never in practice.
- Plus addressing (user+tag) is supported by many providers but not all.

## Questions

**How big can inputs be?**
Inputs are processed address by address, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing address get fixed first.

## Notes on email addresses and headers

Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Internationalized addresses need SMTPUTF8 support end to end. Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Plus addressing (user+tag) is supported by many providers but not all.

## Sample output

```
tegaq [repair] address #1: display names with commas must be quoted
tegaq [note] address #2: a valid syntax says nothing about whether the mailbox exists
tegaq [repair] address #3: internationalized addresses need SMTPUTF8 support end to end
tegaq [pass] address #4: header lines must be folded under 998 characters
tegaq [pass] address #5: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tegaq only handles starttls count for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
