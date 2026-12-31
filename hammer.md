# cepov

I wrote cepov after the third time homoglyph stats in URLs broke a release; it is one Python file.

cepov - homoglyph stats for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cepov sample.url
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Motivation

The short version: a path of /a/../b normalizes to /b, which some proxies skip. Also, query parameter order is not significant to most servers but breaks naive caching.

## What it catches

- Percent-encoding is case-insensitive in hex digits but many tools compare bytes.
- Internationalized domain names are compared in punycode form.
- Default ports (80, 443) are usually dropped in canonical form.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**How big can inputs be?**
Inputs are processed URL by URL, so size is bounded by disk, not memory.

**Will it modify my URLs?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on URLs

A path of /a/../b normalizes to /b, which some proxies skip. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Internationalized domain names are compared in punycode form. Default ports (80, 443) are usually dropped in canonical form. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
cepov [pass] URL #1: a path of /a/../b normalizes to /b, which some proxies skip
cepov [pass] URL #2: query parameter order is not significant to most servers but
cepov [repair] URL #3: percent-encoding is case-insensitive in hex digits but many 
cepov [note] URL #4: internationalized domain names are compared in punycode form
cepov [pass] URL #5: default ports (80, 443) are usually dropped in canonical for
cepov [pass] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
cepov [pass] URL #7: a path of /a/../b normalizes to /b, which some proxies skip
cepov [repair] URL #8: query parameter order is not significant to most servers but
cepov [repair] URL #9: percent-encoding is case-insensitive in hex digits but many 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
