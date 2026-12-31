# wanin

wanin is a TypeScript utility that inspects dates and durations for sunset trace issues and returns a precise exit code.

wanin - sunset trace for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx wanin sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

It is easy to assume this is solved. It is not: leap seconds exist in UTC but most systems ignore them, while adding a month to January 31 has no single right answer.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Time zone abbreviations like CST are ambiguous across regions.
- The IANA time zone database changes several times a year.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. The IANA time zone database changes several times a year.

## Sample output

```
wanin [repair] timestamp #1: leap seconds exist in UTC but most systems ignore them
wanin [pass] timestamp #2: adding a month to January 31 has no single right answer
wanin [note] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
wanin [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
wanin [repair] timestamp #5: time zone abbreviations like CST are ambiguous across region
wanin [repair] timestamp #6: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wanin only handles sunset trace for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
