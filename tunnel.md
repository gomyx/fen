# sikiq

sikiq is a TypeScript utility that inspects measured quantities for stone scan issues and returns a precise exit code.

sikiq - stone scan for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: US customary and imperial gallons differ by about 20 percent. Also, kB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Running it

```sh
npx sikiq sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Dimensionless ratios still need a stated base to compare.
- Floating-point rounding makes repeated unit conversion drift.
- The abbreviation m can mean metre or minute depending on context.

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
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed quantitys are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

US customary and imperial gallons differ by about 20 percent. KB means 1000 bytes and KiB means 1024, and tools mix them freely. Dimensionless ratios still need a stated base to compare. Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.

## Sample output

```
sikiq [pass] quantity #1: US customary and imperial gallons differ by about 20 percent
sikiq [repair] quantity #2: kB means 1000 bytes and KiB means 1024, and tools mix them f
sikiq [note] quantity #3: dimensionless ratios still need a stated base to compare
sikiq [repair] quantity #4: floating-point rounding makes repeated unit conversion drift
sikiq [repair] quantity #5: the abbreviation m can mean metre or minute depending on con
sikiq [repair] quantity #6: Fahrenheit-Celsius conversion has an offset, so ratios do no
sikiq [note] quantity #7: US customary and imperial gallons differ by about 20 percent
sikiq [note] quantity #8: kB means 1000 bytes and KiB means 1024, and tools mix them f
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

sikiq only handles stone scan for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
