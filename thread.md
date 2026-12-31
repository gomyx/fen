# xuvuk

xuvuk is a TypeScript utility that inspects dates and durations for stratum diff issues and returns a precise exit code.

xuvuk - stratum diff for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. Epoch timestamps can be seconds, milliseconds or microseconds. On top of that, time zone abbreviations like CST are ambiguous across regions.

## Running it

```sh
npx xuvuk sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- The IANA time zone database changes several times a year.
- Adding a month to January 31 has no single right answer.
- Leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
xuvuk [pass] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
xuvuk [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
xuvuk [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
xuvuk [repair] timestamp #4: the IANA time zone database changes several times a year
xuvuk [repair] timestamp #5: adding a month to January 31 has no single right answer
xuvuk [repair] timestamp #6: leap seconds exist in UTC but most systems ignore them
xuvuk [note] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
xuvuk [repair] timestamp #8: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xuvuk only handles stratum diff for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
