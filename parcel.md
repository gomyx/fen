# ruhiw

ruhiw is a TypeScript utility that inspects dates and durations for recur trace issues and returns a precise exit code.

ruhiw - recur trace for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx ruhiw sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Epoch timestamps can be seconds, milliseconds or microseconds.
- Adding a month to January 31 has no single right answer.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. Adding a month to January 31 has no single right answer. The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
ruhiw [repair] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
ruhiw [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
ruhiw [pass] timestamp #3: epoch timestamps can be seconds, milliseconds or microsecond
ruhiw [pass] timestamp #4: adding a month to January 31 has no single right answer
ruhiw [pass] timestamp #5: the IANA time zone database changes several times a year
ruhiw [repair] timestamp #6: leap seconds exist in UTC but most systems ignore them
ruhiw [note] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
ruhiw [note] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

ruhiw only handles recur trace for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
