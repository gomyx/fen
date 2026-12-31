# hejox

I wrote hejox after the third time homoglyph guard in URLs broke a release; it is one Python file.

hejox - homoglyph guard for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hejox sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, default ports (80, 443) are usually dropped in canonical form.

## What it catches

- Internationalized domain names are compared in punycode form.
- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.
- Query parameter order is not significant to most servers but breaks naive caching.

## Questions

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. The WHATWG URL standard and RFC 3986 parse some inputs differently. Query parameter order is not significant to most servers but breaks naive caching.

## Sample output

```
hejox [note] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
hejox [pass] URL #2: default ports (80, 443) are usually dropped in canonical for
hejox [pass] URL #3: internationalized domain names are compared in punycode form
hejox [repair] URL #4: percent-encoding is case-insensitive in hex digits but many 
hejox [note] URL #5: the WHATWG URL standard and RFC 3986 parse some inputs diffe
hejox [repair] URL #6: query parameter order is not significant to most servers but
hejox [repair] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
hejox [pass] URL #8: default ports (80, 443) are usually dropped in canonical for
hejox [repair] URL #9: internationalized domain names are compared in punycode form
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
