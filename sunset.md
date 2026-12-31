# gufoz

I wrote gufoz after the third time keystore guard in TLS certificates broke a release; it is one Python file.

gufoz - keystore guard for TLS certificates, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

It is easy to assume this is solved. It is not: wildcards cover exactly one label, not sub-subdomains, while clock skew on a client makes a fresh certificate look not-yet-valid.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m gufoz sample.tls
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
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N certificates |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## What it catches

- Public certificate lifetimes are capped and keep getting shorter.
- Intermediate certificates must be sent by the server; clients rarely fetch them.
- PEM bundles can hold certificates in any order, but servers expect leaf first.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my TLS certificates?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed certificate by certificate, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing certificate get fixed first.

## Notes on TLS certificates

Wildcards cover exactly one label, not sub-subdomains. Clock skew on a client makes a fresh certificate look not-yet-valid. Public certificate lifetimes are capped and keep getting shorter. Intermediate certificates must be sent by the server; clients rarely fetch them. PEM bundles can hold certificates in any order, but servers expect leaf first. The subject CN is ignored by modern clients when a SAN extension is present.

## Sample output

```
gufoz [pass] certificate #1: wildcards cover exactly one label, not sub-subdomains
gufoz [pass] certificate #2: clock skew on a client makes a fresh certificate look not-ye
gufoz [pass] certificate #3: public certificate lifetimes are capped and keep getting sho
gufoz [repair] certificate #4: intermediate certificates must be sent by the server; client
gufoz [note] certificate #5: PEM bundles can hold certificates in any order, but servers 
gufoz [pass] certificate #6: the subject CN is ignored by modern clients when a SAN exten
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
