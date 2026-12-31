# beqix

beqix is a TypeScript utility that inspects version strings for breaking stats issues and returns a precise exit code.

beqix - breaking stats for version strings, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

It is easy to assume this is solved. It is not: leading zeros in numeric fields are invalid, while pre-release versions sort before the release with the same core version.

## Running it

```sh
npx beqix sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Numeric pre-release identifiers compare numerically, others lexically.
- Build metadata after + is ignored for precedence.
- Caret ranges treat 0.x versions differently from 1.x and above.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Numeric pre-release identifiers compare numerically, others lexically. Build metadata after + is ignored for precedence. Caret ranges treat 0.x versions differently from 1.x and above. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
beqix [pass] version #1: leading zeros in numeric fields are invalid
beqix [note] version #2: pre-release versions sort before the release with the same c
beqix [note] version #3: numeric pre-release identifiers compare numerically, others 
beqix [pass] version #4: build metadata after + is ignored for precedence
beqix [pass] version #5: caret ranges treat 0.x versions differently from 1.x and abo
beqix [pass] version #6: a leading v is common in tags but not part of the semver gra
beqix [repair] version #7: leading zeros in numeric fields are invalid
beqix [note] version #8: pre-release versions sort before the release with the same c
beqix [pass] version #9: numeric pre-release identifiers compare numerically, others 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

beqix only handles breaking stats for version strings. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
