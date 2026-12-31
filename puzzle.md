# gexob

I wrote gexob after the third time uri fix in DNS records broke a release; it is one TypeScript file.

gexob - uri fix for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: TXT records longer than 255 bytes are split into several strings. Also, SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx gexob sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A CNAME cannot coexist with other records at the same name.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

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

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types.

## Sample output

```
gexob [repair] record #1: TXT records longer than 255 bytes are split into several str
gexob [repair] record #2: SPF allows at most 10 DNS lookups during evaluation
gexob [repair] record #3: a CNAME cannot coexist with other records at the same name
gexob [pass] record #4: trailing dots make a name absolute; without one it may be co
gexob [note] record #5: TTLs are cached by resolvers, so lowering one takes effect o
gexob [repair] record #6: wildcard records do not match names that exist with other ty
gexob [pass] record #7: TXT records longer than 255 bytes are split into several str
gexob [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

gexob only handles uri fix for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
