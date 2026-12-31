# rafih

I wrote rafih after the third time replicas report in Dockerfiles broke a release; it is one Python file.

rafih - replicas report for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m rafih sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: shell-form CMD runs under /bin/sh -c and does not receive signals directly. Also, a .dockerignore file controls what reaches the build context.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
rafih [note] instruction #1: shell-form CMD runs under /bin/sh -c and does not receive si
rafih [note] instruction #2: a .dockerignore file controls what reaches the build context
rafih [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
rafih [note] instruction #4: build arguments declared before FROM are only visible to FRO
rafih [note] instruction #5: the latest tag is mutable and breaks reproducible builds
rafih [repair] instruction #6: ADD auto-extracts local tar archives while COPY does not
rafih [repair] instruction #7: shell-form CMD runs under /bin/sh -c and does not receive si
rafih [pass] instruction #8: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
