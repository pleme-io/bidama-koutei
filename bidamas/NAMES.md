# The bidama name ledger

Every bidama and level in this repository has a row here, carried from pleme-io/blue's `bidamas/NAMES.md` when the bidama moved.

## The ledger

| name | kanji | gloss | swept | verdict | note |
|---|---|---|---|---|---|
| `koutei` | 工程 | one step of a pipeline as GitHub Actions runs it — `INPUT_*` inputs, outputs and the step summary written with collision-safe heredoc delimiters, annotations escaped as GitHub reads them, failing the step, and a `blue check --format json` diagnostic as an annotation at its span; the `run.b` side of every blue `pleme-io/actions` action | 2026-10-27 | KEEP | Swept 2026-10-27 with `rg --no-ignore -l -w -i` over the pleme-io root (control `shikumi` = 1700 files, `caixa` = 138 dirs): `koutei` 0 content hits, 0 repo dirs, 0 design docs, 0 bidamas. Rejected first: `tejun` (手順, procedure) is a live repo directory. Near-homophone `kotei` (固定, fixed) appears once, as a word in a blue runtime test fixture (`resolution_order.rs`), not a claim. 工程 is the plain word for one stage of a production process, which is what a CI step is. |
