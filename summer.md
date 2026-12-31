# cituq

I wrote cituq after the third time slim sort in Dockerfiles broke a release; it is one Python file.

cituq - slim sort for Dockerfiles, in Python


## Links

- [Releases](https://github.com/gomyx/fen/releases) and [wiki](https://github.com/gomyx/fen/wiki)

## Motivation

The short version: build arguments declared before FROM are only visible to FROM lines. Also, the latest tag is mutable and breaks reproducible builds.

## Running it

```sh
python -m cituq sample.docker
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
- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- A .dockerignore file controls what reaches the build context.
- ADD auto-extracts local tar archives while COPY does not.

## Getting it

```sh
pip install git+https://github.com/gomyx/fen
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |

## Known gaps

Malformed instructions are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not.

## Sample output

```
cituq [note] instruction #1: build arguments declared before FROM are only visible to FRO
cituq [note] instruction #2: the latest tag is mutable and breaks reproducible builds
cituq [pass] instruction #3: each RUN line creates a layer, so cleanup in a later line do
cituq [repair] instruction #4: shell-form CMD runs under /bin/sh -c and does not receive si
cituq [repair] instruction #5: a .dockerignore file controls what reaches the build context
cituq [pass] instruction #6: ADD auto-extracts local tar archives while COPY does not
cituq [note] instruction #7: build arguments declared before FROM are only visible to FRO
cituq [repair] instruction #8: the latest tag is mutable and breaks reproducible builds
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

cituq only handles slim sort for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
