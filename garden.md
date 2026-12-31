# kaken

I wrote kaken after the third time stopsignal diff in Dockerfiles broke a release; it is one Python file.

kaken - stopsignal diff for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m kaken sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A .dockerignore file controls what reaches the build context.
- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `-` | read from stdin |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
kaken [note] instruction #1: build arguments declared before FROM are only visible to FRO
kaken [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
kaken [pass] instruction #3: a .dockerignore file controls what reaches the build context
kaken [pass] instruction #4: each RUN line creates a layer, so cleanup in a later line do
kaken [repair] instruction #5: shell-form CMD runs under /bin/sh -c and does not receive si
kaken [pass] instruction #6: the latest tag is mutable and breaks reproducible builds
kaken [pass] instruction #7: build arguments declared before FROM are only visible to FRO
kaken [note] instruction #8: ADD auto-extracts local tar archives while COPY does not
kaken [note] instruction #9: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.
