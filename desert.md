# jivaj

I wrote jivaj after the third time separator report in YAML documents broke a release; it is one TypeScript file.

jivaj - separator report for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Running it

```sh
npx jivaj sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

Background. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. On top of that, YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## What it catches

- Anchors and aliases can expand exponentially (the billion laughs pattern).
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- A document can hold several streams separated by ---.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed documents are flagged, not repaired.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. A document can hold several streams separated by ---. Tabs are not allowed for indentation, only spaces.

## Sample output

```
jivaj [pass] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
jivaj [note] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
jivaj [pass] document #3: anchors and aliases can expand exponentially (the billion la
jivaj [note] document #4: the Norway problem: unquoted NO, off and y become booleans u
jivaj [pass] document #5: a document can hold several streams separated by ---
jivaj [repair] document #6: tabs are not allowed for indentation, only spaces
jivaj [repair] document #7: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
jivaj [note] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
jivaj [note] document #9: anchors and aliases can expand exponentially (the billion la
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
