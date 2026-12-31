# wehog

I wrote wehog after the third time mole trace in measured quantities broke a release; it is one TypeScript file.

wehog - mole trace for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx wehog sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- The abbreviation m can mean metre or minute depending on context.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N quantitys |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context. Floating-point rounding makes repeated unit conversion drift.

## Sample output

```
wehog [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
wehog [repair] quantity #2: dimensionless ratios still need a stated base to compare
wehog [repair] quantity #3: US customary and imperial gallons differ by about 20 percent
wehog [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
wehog [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
wehog [note] quantity #6: floating-point rounding makes repeated unit conversion drift
wehog [repair] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
wehog [repair] quantity #8: dimensionless ratios still need a stated base to compare
wehog [pass] quantity #9: US customary and imperial gallons differ by about 20 percent
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wehog only handles mole trace for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
