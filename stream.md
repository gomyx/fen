# nuquj

nuquj is a TypeScript utility that inspects measured quantities for kelvin watch issues and returns a precise exit code.

nuquj - kelvin watch for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: the abbreviation m can mean metre or minute depending on context. Also, floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nuquj sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift. Dimensionless ratios still need a stated base to compare. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
nuquj [pass] quantity #1: the abbreviation m can mean metre or minute depending on con
nuquj [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
nuquj [note] quantity #3: dimensionless ratios still need a stated base to compare
nuquj [repair] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
nuquj [repair] quantity #5: US customary and imperial gallons differ by about 20 percent
nuquj [repair] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
nuquj [pass] quantity #7: the abbreviation m can mean metre or minute depending on con
nuquj [note] quantity #8: floating-point rounding makes repeated unit conversion drift
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
