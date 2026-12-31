# tileq

tileq is a Python utility that inspects Dockerfiles for dockerfile count issues and returns a precise exit code.

tileq - dockerfile count for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m tileq sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Build arguments declared before FROM are only visible to FROM lines.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.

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
| `--limit N` | inspect at most N instructions |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. The latest tag is mutable and breaks reproducible builds. Build arguments declared before FROM are only visible to FROM lines. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
tileq [note] instruction #1: a .dockerignore file controls what reaches the build context
tileq [repair] instruction #2: the latest tag is mutable and breaks reproducible builds
tileq [pass] instruction #3: build arguments declared before FROM are only visible to FRO
tileq [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
tileq [repair] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
tileq [note] instruction #6: ADD auto-extracts local tar archives while COPY does not
tileq [note] instruction #7: a .dockerignore file controls what reaches the build context
tileq [repair] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
