# lifud

lifud is a Python utility that inspects TLS certificates for protocol map issues and returns a precise exit code.

lifud - protocol map for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lifud sample.tls
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.tls"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |

## Motivation

Background. Intermediate certificates must be sent by the server; clients rarely fetch them. On top of that, the subject CN is ignored by modern clients when a SAN extension is present.

## What it catches

- PEM bundles can hold certificates in any order, but servers expect leaf first.
- Clock skew on a client makes a fresh certificate look not-yet-valid.
- Public certificate lifetimes are capped and keep getting shorter.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TLS certificates

Intermediate certificates must be sent by the server; clients rarely fetch them. The subject CN is ignored by modern clients when a SAN extension is present. PEM bundles can hold certificates in any order, but servers expect leaf first. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Wildcards cover exactly one label, not sub-subdomains.

## Sample output

```
lifud [repair] certificate #1: intermediate certificates must be sent by the server; client
lifud [repair] certificate #2: the subject CN is ignored by modern clients when a SAN exten
lifud [repair] certificate #3: PEM bundles can hold certificates in any order, but servers 
lifud [pass] certificate #4: clock skew on a client makes a fresh certificate look not-ye
lifud [pass] certificate #5: public certificate lifetimes are capped and keep getting sho
lifud [note] certificate #6: wildcards cover exactly one label, not sub-subdomains
lifud [repair] certificate #7: intermediate certificates must be sent by the server; client
lifud [note] certificate #8: the subject CN is ignored by modern clients when a SAN exten
lifud [repair] certificate #9: PEM bundles can hold certificates in any order, but servers 
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.
