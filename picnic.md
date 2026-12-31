# xafis

xafis is a TypeScript utility that inspects YAML documents for override stats issues and returns a precise exit code.

xafis - override stats for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

It is easy to assume this is solved. It is not: tabs are not allowed for indentation, only spaces, while YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Running it

```sh
npx xafis sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop.
- A document can hold several streams separated by ---.
- Anchors and aliases can expand exponentially (the billion laughs pattern).

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N documents |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on YAML documents

Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings. Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. A document can hold several streams separated by ---. Anchors and aliases can expand exponentially (the billion laughs pattern). The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.

## Sample output

```
xafis [pass] document #1: tabs are not allowed for indentation, only spaces
xafis [pass] document #2: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
xafis [repair] document #3: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
xafis [note] document #4: a document can hold several streams separated by ---
xafis [repair] document #5: anchors and aliases can expand exponentially (the billion la
xafis [repair] document #6: the Norway problem: unquoted NO, off and y become booleans u
xafis [repair] document #7: tabs are not allowed for indentation, only spaces
xafis [note] document #8: YAML 1.1 and 1.2 disagree on octal literals and boolean spel
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

xafis only handles override stats for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

xafis only handles override stats for YAML documents. Anything else is left to other tools.
