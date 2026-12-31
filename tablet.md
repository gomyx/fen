# qevix

I wrote qevix after the third time bar sort in measured quantities broke a release; it is one TypeScript file.

qevix - bar sort for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Running it

```sh
npx qevix sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: Fahrenheit-Celsius conversion has an offset, so ratios do not survive it, while kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.
- Dimensionless ratios still need a stated base to compare.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N quantitys |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed quantity by quantity, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Dimensionless ratios still need a stated base to compare.

## Sample output

```
qevix [pass] quantity #1: Fahrenheit-Celsius conversion has an offset, so ratios do no
qevix [pass] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
qevix [note] quantity #3: US customary and imperial gallons differ by about 20 percent
qevix [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
qevix [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
