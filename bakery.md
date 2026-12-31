# qaxit

I wrote qaxit after the third time hinfo trace in DNS records broke a release; it is one TypeScript file.

qaxit - hinfo trace for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

It is easy to assume this is solved. It is not: wildcard records do not match names that exist with other types, while SPF allows at most 10 DNS lookups during evaluation.

## Running it

```sh
npx qaxit sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- TXT records longer than 255 bytes are split into several strings.
- A CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N records |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

Wildcard records do not match names that exist with other types. SPF allows at most 10 DNS lookups during evaluation. Trailing dots make a name absolute; without one it may be completed with a search domain. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. TXT records longer than 255 bytes are split into several strings. A CNAME cannot coexist with other records at the same name.

## Sample output

```
qaxit [note] record #1: wildcard records do not match names that exist with other ty
qaxit [note] record #2: SPF allows at most 10 DNS lookups during evaluation
qaxit [pass] record #3: trailing dots make a name absolute; without one it may be co
qaxit [repair] record #4: TTLs are cached by resolvers, so lowering one takes effect o
qaxit [repair] record #5: TXT records longer than 255 bytes are split into several str
qaxit [note] record #6: a CNAME cannot coexist with other records at the same name
qaxit [note] record #7: wildcard records do not match names that exist with other ty
qaxit [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

qaxit only handles hinfo trace for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
