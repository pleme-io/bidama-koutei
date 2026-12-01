# bidama-koutei

koutei (工程): one step of a pipeline as GitHub Actions runs it — `INPUT_*` inputs, outputs and the step summary written with collision-safe heredoc delimiters, annotations escaped as GitHub reads them, failing the step, and a `blue check --format json` diagnostic as an annotation at its span; the `run.b` side of every blue `pleme-io/actions` action

koutei (工程): a blue bidama: one step of a pipeline as GitHub Actions runs it — `INPUT_*` inputs, outputs and the step summary written with collision-safe heredoc delimiters, annotations escaped as GitHub reads them, failing the step, and a `blue check --format json` diagnostic as an annotation at...

## Use

In a project's Bluefile:

```
source("bidama-koutei", "github:pleme-io/bidama-koutei", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("koutei", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/koutei/koutei.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/koutei` with its history.
