# masux

I wrote masux after the third time ecdhe map in TLS certificates broke a release; it is one Python file.

masux - ecdhe map for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: wildcards cover exactly one label, not sub-subdomains. Also, PEM bundles can hold certificates in any order, but servers expect leaf first.

## Running it

```sh
python -m masux sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Intermediate certificates must be sent by the server; clients rarely fetch them.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.
- Clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N certificates |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed certificates are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Intermediate certificates must be sent by the server; clients rarely fetch them. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
masux [note] certificate #1: wildcards cover exactly one label, not sub-subdomains
masux [pass] certificate #2: PEM bundles can hold certificates in any order, but servers 
masux [note] certificate #3: intermediate certificates must be sent by the server; client
masux [note] certificate #4: public certificate lifetimes are capped and keep getting sho
masux [pass] certificate #5: the subject CN is ignored by modern clients when a SAN exten
masux [repair] certificate #6: clock skew on a client makes a fresh certificate look not-ye
masux [note] certificate #7: wildcards cover exactly one label, not sub-subdomains
masux [note] certificate #8: PEM bundles can hold certificates in any order, but servers 
masux [note] certificate #9: intermediate certificates must be sent by the server; client
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
