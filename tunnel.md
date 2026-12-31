# famec

I wrote famec after the third time alphanum audit in version strings broke a release; it is one TypeScript file.

famec - alphanum audit for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, pre-release versions sort before the release with the same core version.

## Running it

```sh
npx famec sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Build metadata after + is ignored for precedence.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N versions |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Build metadata after + is ignored for precedence. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
famec [pass] version #1: numeric pre-release identifiers compare numerically, others 
famec [note] version #2: pre-release versions sort before the release with the same c
famec [note] version #3: leading zeros in numeric fields are invalid
famec [pass] version #4: caret ranges treat 0.x versions differently from 1.x and abo
famec [note] version #5: build metadata after + is ignored for precedence
famec [pass] version #6: a leading v is common in tags but not part of the semver gra
famec [pass] version #7: numeric pre-release identifiers compare numerically, others 
famec [repair] version #8: pre-release versions sort before the release with the same c
famec [note] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

famec only handles alphanum audit for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
