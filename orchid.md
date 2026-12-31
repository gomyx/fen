# wexeq

I wrote wexeq after the third time http stats in URLs broke a release; it is one Python file.

wexeq - http stats for URLs, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. The WHATWG URL standard and RFC 3986 parse some inputs differently. On top of that, a path of /a/../b normalizes to /b, which some proxies skip.

## Running it

```sh
python -m wexeq sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Default ports (80, 443) are usually dropped in canonical form.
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
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

The WHATWG URL standard and RFC 3986 parse some inputs differently. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. Query parameter order is not significant to most servers but breaks naive caching. Percent-encoding is case-insensitive in hex digits but many tools compare bytes.

## Sample output

```
wexeq [note] URL #1: the WHATWG URL standard and RFC 3986 parse some inputs diffe
wexeq [note] URL #2: a path of /a/../b normalizes to /b, which some proxies skip
wexeq [pass] URL #3: default ports (80, 443) are usually dropped in canonical for
wexeq [repair] URL #4: internationalized domain names are compared in punycode form
wexeq [repair] URL #5: query parameter order is not significant to most servers but
wexeq [pass] URL #6: percent-encoding is case-insensitive in hex digits but many 
wexeq [repair] URL #7: the WHATWG URL standard and RFC 3986 parse some inputs diffe
wexeq [pass] URL #8: a path of /a/../b normalizes to /b, which some proxies skip
wexeq [repair] URL #9: default ports (80, 443) are usually dropped in canonical for
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

wexeq only handles http stats for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
