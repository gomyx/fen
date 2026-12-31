# nogiw

nogiw is a Python utility that inspects Dockerfiles for image trace issues and returns a precise exit code.

nogiw - image trace for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

It is easy to assume this is solved. It is not: build arguments declared before FROM are only visible to FROM lines, while a .dockerignore file controls what reaches the build context.

## Running it

```sh
python -m nogiw sample.docker
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- ADD auto-extracts local tar archives while COPY does not.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
nogiw [note] instruction #1: build arguments declared before FROM are only visible to FRO
nogiw [repair] instruction #2: a .dockerignore file controls what reaches the build context
nogiw [repair] instruction #3: ADD auto-extracts local tar archives while COPY does not
nogiw [repair] instruction #4: each RUN line creates a layer, so cleanup in a later line do
nogiw [repair] instruction #5: the latest tag is mutable and breaks reproducible builds
nogiw [pass] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
nogiw [pass] instruction #7: build arguments declared before FROM are only visible to FRO
nogiw [repair] instruction #8: a .dockerignore file controls what reaches the build context
nogiw [repair] instruction #9: ADD auto-extracts local tar archives while COPY does not
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
