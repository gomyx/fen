# xicab

I wrote xicab after the third time document trace in YAML documents broke a release; it is one TypeScript file.

xicab - document trace for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. Anchors and aliases can expand exponentially (the billion laughs pattern). On top of that, a document can hold several streams separated by ---.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx xicab sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N documents |
| `-` | read from stdin |

## What it catches

- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.
- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- Tabs are not allowed for indentation, only spaces.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed document by document, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on YAML documents

Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Tabs are not allowed for indentation, only spaces. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
xicab [note] document #1: anchors and aliases can expand exponentially (the billion la
xicab [note] document #2: a document can hold several streams separated by ---
xicab [note] document #3: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xicab [pass] document #4: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xicab [note] document #5: tabs are not allowed for indentation, only spaces
xicab [repair] document #6: the Norway problem: unquoted NO, off and y become booleans u
xicab [repair] document #7: anchors and aliases can expand exponentially (the billion la
xicab [pass] document #8: a document can hold several streams separated by ---
xicab [note] document #9: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
