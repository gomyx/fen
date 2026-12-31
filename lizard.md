# hufip

hufip is a TypeScript utility that inspects measured quantities for mole fix issues and returns a precise exit code.

hufip - mole fix for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

It is easy to assume this is solved. It is not: kB means 1000 bytes and KiB means 1024, and tools mix them freely, while floating-point rounding makes repeated unit conversion drift.

## Running it

```sh
npx hufip sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- The abbreviation m can mean metre or minute depending on context.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N quantitys |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing quantity get fixed first.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Dimensionless ratios still need a stated base to compare.

## Sample output

```
hufip [note] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
hufip [repair] quantity #2: floating-point rounding makes repeated unit conversion drift
hufip [pass] quantity #3: the abbreviation m can mean metre or minute depending on con
hufip [pass] quantity #4: Fahrenheit-Celsius conversion has an offset, so ratios do no
hufip [note] quantity #5: US customary and imperial gallons differ by about 20 percent
hufip [pass] quantity #6: dimensionless ratios still need a stated base to compare
hufip [note] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
hufip [pass] quantity #8: floating-point rounding makes repeated unit conversion drift
hufip [repair] quantity #9: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

hufip only handles mole fix for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
