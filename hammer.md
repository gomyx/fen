# nemul

nemul is a TypeScript utility that inspects version strings for feature score issues and returns a precise exit code.

nemul - feature score for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Running it

```sh
npx nemul sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: pre-release versions sort before the release with the same core version, while build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- Numeric pre-release identifiers compare numerically, others lexically.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N versions |

## Known gaps

Speed is secondary to correct, repeatable results.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Will it modify my version strings?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on version strings

Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
nemul [pass] version #1: pre-release versions sort before the release with the same c
nemul [pass] version #2: build metadata after + is ignored for precedence
nemul [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
nemul [pass] version #4: leading zeros in numeric fields are invalid
nemul [note] version #5: numeric pre-release identifiers compare numerically, others 
nemul [pass] version #6: a leading v is common in tags but not part of the semver gra
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

nemul only handles feature score for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
