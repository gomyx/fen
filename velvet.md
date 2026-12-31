# nujis

nujis is a Python utility that inspects URLs for netloc score issues and returns a precise exit code.

nujis - netloc score for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: the WHATWG URL standard and RFC 3986 parse some inputs differently. Also, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m nujis sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- A path of /a/../b normalizes to /b, which some proxies skip.
- Internationalized domain names are compared in punycode form.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N URLs |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
nujis [pass] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nujis [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
nujis [repair] URL #3: percent-encoding is case-insensitive in hex digits but many 
nujis [note] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
nujis [pass] URL #5: internationalized domain names are compared in punycode form
nujis [repair] URL #6: query parameter order is not significant to most servers but
nujis [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
nujis [note] URL #8: default ports (80, 443) are usually dropped in canonical for
nujis [note] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

nujis only handles netloc score for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
