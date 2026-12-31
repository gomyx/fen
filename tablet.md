# kuvah

kuvah is a Python utility that inspects URLs for authority summary issues and returns a precise exit code.

kuvah - authority summary for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: internationalized domain names are compared in punycode form. Also, default ports (80, 443) are usually dropped in canonical form.

## Running it

```sh
python -m kuvah sample.url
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
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
kuvah [pass] URL #1: internationalized domain names are compared in punycode form
kuvah [repair] URL #2: default ports (80, 443) are usually dropped in canonical for
kuvah [repair] URL #3: percent-encoding is case-insensitive in hex digits but many 
kuvah [repair] URL #4: a path of /a/../b normalizes to /b, which some proxies skip
kuvah [pass] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
kuvah [pass] URL #6: query parameter order is not significant to most servers but
kuvah [note] URL #7: internationalized domain names are compared in punycode form
kuvah [repair] URL #8: default ports (80, 443) are usually dropped in canonical for
kuvah [note] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
