# kejov

I wrote kejov after the third time opaque guard in URLs broke a release; it is one Python file.

kejov - opaque guard for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. Query parameter order is not significant to most servers but breaks naive caching. On top of that, percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kejov sample.url
```

From code:

```python
from main import run

code = run(["--write", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N URLs |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- A path of /a/../b normalizes to /b, which some proxies skip.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing URL get fixed first.

## Notes on URLs

Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. A path of /a/../b normalizes to /b, which some proxies skip. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
kejov [pass] URL #1: query parameter order is not significant to most servers but
kejov [repair] URL #2: percent-encoding is case-insensitive in hex digits but many 
kejov [note] URL #3: default ports (80, 443) are usually dropped in canonical for
kejov [pass] URL #4: internationalized domain names are compared in punycode form
kejov [pass] URL #5: a path of /a/../b normalizes to /b, which some proxies skip
kejov [note] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
