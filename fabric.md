# hifus

I wrote hifus after the third time namespace sort in Dockerfiles broke a release; it is one Python file.

hifus - namespace sort for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m hifus sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. ADD auto-extracts local tar archives while COPY does not. On top of that, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- The latest tag is mutable and breaks reproducible builds.
- A .dockerignore file controls what reaches the build context.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. The latest tag is mutable and breaks reproducible builds. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
hifus [note] instruction #1: ADD auto-extracts local tar archives while COPY does not
hifus [note] instruction #2: each RUN line creates a layer, so cleanup in a later line do
hifus [repair] instruction #3: the latest tag is mutable and breaks reproducible builds
hifus [repair] instruction #4: a .dockerignore file controls what reaches the build context
hifus [pass] instruction #5: build arguments declared before FROM are only visible to FRO
hifus [note] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
hifus [pass] instruction #7: ADD auto-extracts local tar archives while COPY does not
hifus [note] instruction #8: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
