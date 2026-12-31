# wipuj

I wrote wipuj after the third time maintainer guard in Dockerfiles broke a release; it is one Python file.

wipuj - maintainer guard for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

Background. The latest tag is mutable and breaks reproducible builds. On top of that, shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Running it

```sh
python -m wipuj sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- ADD auto-extracts local tar archives while COPY does not.
- A .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. ADD auto-extracts local tar archives while COPY does not. A .dockerignore file controls what reaches the build context.

## Sample output

```
wipuj [pass] instruction #1: the latest tag is mutable and breaks reproducible builds
wipuj [pass] instruction #2: shell-form CMD runs under /bin/sh -c and does not receive si
wipuj [note] instruction #3: each RUN line creates a layer, so cleanup in a later line do
wipuj [note] instruction #4: build arguments declared before FROM are only visible to FRO
wipuj [repair] instruction #5: ADD auto-extracts local tar archives while COPY does not
wipuj [note] instruction #6: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

wipuj only handles maintainer guard for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
