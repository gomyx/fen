# civiv

I wrote civiv after the third time weekend score in dates and durations broke a release; it is one TypeScript file.

civiv - weekend score for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Running it

```sh
npx civiv sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

The short version: epoch timestamps can be seconds, milliseconds or microseconds. Also, time zone abbreviations like CST are ambiguous across regions.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- The IANA time zone database changes several times a year.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my dates and durations?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. The IANA time zone database changes several times a year. Adding a month to January 31 has no single right answer.

## Sample output

```
civiv [note] timestamp #1: epoch timestamps can be seconds, milliseconds or microsecond
civiv [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
civiv [pass] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
civiv [pass] timestamp #4: leap seconds exist in UTC but most systems ignore them
civiv [pass] timestamp #5: the IANA time zone database changes several times a year
civiv [pass] timestamp #6: adding a month to January 31 has no single right answer
civiv [note] timestamp #7: epoch timestamps can be seconds, milliseconds or microsecond
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
