# zipaw

zipaw is a TypeScript utility that inspects dates and durations for booking report issues and returns a precise exit code.

zipaw - booking report for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx zipaw sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## Motivation

It is easy to assume this is solved. It is not: the IANA time zone database changes several times a year, while time zone abbreviations like CST are ambiguous across regions.

## What it catches

- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. Leap seconds exist in UTC but most systems ignore them.

## Sample output

```
zipaw [pass] timestamp #1: the IANA time zone database changes several times a year
zipaw [note] timestamp #2: time zone abbreviations like CST are ambiguous across region
zipaw [repair] timestamp #3: ISO 8601 allows week dates and ordinal dates as well as cale
zipaw [repair] timestamp #4: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

zipaw only handles booking report for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.

## Support

Open an issue with the smallest timestamp that shows the problem, the exact command you ran and the output you expected. Reports with a failing input are fixed first.
