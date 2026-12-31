# sarol

sarol is a TypeScript utility that inspects dates and durations for hhmmss audit issues and returns a precise exit code.

sarol - hhmmss audit for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. Adding a month to January 31 has no single right answer. On top of that, leap seconds exist in UTC but most systems ignore them.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx sarol sample.time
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
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N timestamps |

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.


## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

Adding a month to January 31 has no single right answer. Leap seconds exist in UTC but most systems ignore them. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year.

## Sample output

```
sarol [pass] timestamp #1: adding a month to January 31 has no single right answer
sarol [note] timestamp #2: leap seconds exist in UTC but most systems ignore them
sarol [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
sarol [repair] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
sarol [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
sarol [pass] timestamp #6: the IANA time zone database changes several times a year
sarol [repair] timestamp #7: adding a month to January 31 has no single right answer
sarol [pass] timestamp #8: leap seconds exist in UTC but most systems ignore them
sarol [pass] timestamp #9: time zone abbreviations like CST are ambiguous across region
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
