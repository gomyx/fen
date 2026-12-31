# tuqux

I wrote tuqux after the third time micro watch in measured quantities broke a release; it is one TypeScript file.

tuqux - micro watch for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: kB means 1000 bytes and KiB means 1024, and tools mix them freely. Also, dimensionless ratios still need a stated base to compare.

## Running it

```sh
npx tuqux sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Floating-point rounding makes repeated unit conversion drift.
- US customary and imperial gallons differ by about 20 percent.
- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. US customary and imperial gallons differ by about 20 percent. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. The abbreviation m can mean metre or minute depending on context.

## Sample output

```
tuqux [pass] quantity #1: kB means 1000 bytes and KiB means 1024, and tools mix them f
tuqux [pass] quantity #2: dimensionless ratios still need a stated base to compare
tuqux [note] quantity #3: floating-point rounding makes repeated unit conversion drift
tuqux [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
tuqux [pass] quantity #5: Fahrenheit-Celsius conversion has an offset, so ratios do no
tuqux [note] quantity #6: the abbreviation m can mean metre or minute depending on con
tuqux [pass] quantity #7: kB means 1000 bytes and KiB means 1024, and tools mix them f
tuqux [pass] quantity #8: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

tuqux only handles micro watch for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

tuqux only handles micro watch for measured quantities. Anything else is left to other tools.
