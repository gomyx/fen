# kupuq

kupuq is a Python utility that inspects TLS certificates for ciphers summary issues and returns a precise exit code.

kupuq - ciphers summary for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kupuq sample.tls
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N certificates |

## Motivation

The short version: intermediate certificates must be sent by the server; clients rarely fetch them. Also, wildcards cover exactly one label, not sub-subdomains.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Public certificate lifetimes are capped and keep getting shorter.
- The subject CN is ignored by modern clients when a SAN extension is present.

## Questions

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. Wildcards cover exactly one label, not sub-subdomains. PEM bundles can hold certificates in any order, but servers expect leaf first. Public certificate lifetimes are capped and keep getting shorter. The subject CN is ignored by modern clients when a SAN extension is present. Clock skew on a client makes a fresh certificate look not-yet-valid.

## Sample output

```
kupuq [repair] certificate #1: intermediate certificates must be sent by the server; client
kupuq [note] certificate #2: wildcards cover exactly one label, not sub-subdomains
kupuq [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
kupuq [repair] certificate #4: public certificate lifetimes are capped and keep getting sho
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

kupuq only handles ciphers summary for TLS certificates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
