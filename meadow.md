# megor

I wrote megor after the third time nsec3 diff in DNS records broke a release; it is one TypeScript file.

megor - nsec3 diff for DNS records, in TypeScript


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. SPF allows at most 10 DNS lookups during evaluation. On top of that, TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.

## Running it

```sh
npx megor sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Wildcard records do not match names that exist with other types.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- A CNAME cannot coexist with other records at the same name.

## Getting it

```sh
npm install github:gomyx/fen
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--limit N` | inspect at most N records |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. A CNAME cannot coexist with other records at the same name. TXT records longer than 255 bytes are split into several strings.

## Sample output

```
megor [note] record #1: SPF allows at most 10 DNS lookups during evaluation
megor [pass] record #2: TTLs are cached by resolvers, so lowering one takes effect o
megor [note] record #3: wildcard records do not match names that exist with other ty
megor [pass] record #4: trailing dots make a name absolute; without one it may be co
megor [pass] record #5: a CNAME cannot coexist with other records at the same name
megor [pass] record #6: TXT records longer than 255 bytes are split into several str
megor [note] record #7: SPF allows at most 10 DNS lookups during evaluation
megor [note] record #8: TTLs are cached by resolvers, so lowering one takes effect o
megor [repair] record #9: wildcard records do not match names that exist with other ty
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

megor only handles nsec3 diff for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
