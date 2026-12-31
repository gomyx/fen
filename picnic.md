# fuluw

I wrote fuluw after the third time psi sort in measured quantities broke a release; it is one TypeScript file.

fuluw - psi sort for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: dimensionless ratios still need a stated base to compare. Also, the abbreviation m can mean metre or minute depending on context.

## Running it

```sh
npx fuluw sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- US customary and imperial gallons differ by about 20 percent.
- Floating-point rounding makes repeated unit conversion drift.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N quantitys |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on measured quantities

Dimensionless ratios still need a stated base to compare. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. US customary and imperial gallons differ by about 20 percent. Floating-point rounding makes repeated unit conversion drift. KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Sample output

```
fuluw [repair] quantity #1: dimensionless ratios still need a stated base to compare
fuluw [note] quantity #2: the abbreviation m can mean metre or minute depending on con
fuluw [note] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
fuluw [repair] quantity #4: US customary and imperial gallons differ by about 20 percent
fuluw [note] quantity #5: floating-point rounding makes repeated unit conversion drift
fuluw [note] quantity #6: kB means 1000 bytes and KiB means 1024, and tools mix them f
fuluw [pass] quantity #7: dimensionless ratios still need a stated base to compare
fuluw [pass] quantity #8: the abbreviation m can mean metre or minute depending on con
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

fuluw only handles psi sort for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
