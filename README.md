<p align="center">
  <img src="assets/wordmark.svg" alt="baoc — a blood drop with a terminal prompt glyph next to the baoc wordmark" width="440">
</p>

<h1 align="center">baoc</h1>

<p align="center">
  A clean-room reimplementation of the Advent of Code CLI (<a href="https://github.com/scarvalhojr/aoc-cli"><code>aoc-cli</code></a>) in <a href="https://github.com/anomalyco/blood">Blood</a>.
</p>

<p align="center">
  <strong>Status: BLOCKED</strong> on the Blood compiler/stdlib release — expected week of Dec 14, 2026 · <a href="https://github.com/WillCraig/baoc/issues/1">issue #1</a>
</p>

<hr>

A clean-room reimplementation of [`scarvalhojr/aoc-cli`](https://github.com/scarvalhojr/aoc-cli)
(the Rust `aoc` tool: read puzzle descriptions, download puzzle input, submit
answers, show calendar/stars from the terminal) — reimplemented from scratch in
[Blood](https://github.com/anomalyco/blood), the language by Kit Langton /
Anomaly.

## Naming

Follows the Blood tools naming pattern (`bgrep`, `bfd`, `bdu`, `bjq`, `bawk`)
— so `baoc`: **b**lood **a**dvent **o**f **c**ode.

## Status: BLOCKED / waiting

The Blood compiler + standard library source has **not been released yet**
(public placeholder repo as of Dec 12, 2026; source expected the week of
Dec 14, 2026).

No implementation until the real syntax / stdlib / docs land. This repo
currently contains only planning/scaffold documents (`SPEC.md`,
`docs/ROADMAP.md`) — deliberately no source files with invented Blood syntax.

## Clean-room rule

Implement from `aoc-cli`'s documented and observed behavior and its README.
Do **not** copy its Rust source code.

See [`SPEC.md`](SPEC.md) for the full clean-room spec and unblock criteria.

## Advent of Code etiquette

- Fetch each puzzle / input **once** and cache it — never hammer
  `adventofcode.com`.
- Include a proper `User-Agent` with contact info on every request.
- Never commit a session cookie (see `.gitignore`).

## Planned command surface

Mirroring `aoc-cli`:

- `baoc read` — print the puzzle description for a day/year
- `baoc download` — download the puzzle input for a day/year
- `baoc submit` — submit an answer for a day/year/part
- `baoc calendar` — show the Advent calendar and stars earned

With `--year` / `--day` options, puzzle input caching, and session auth via
`~/.adventofcode.session` file or the `ADVENT_OF_CODE_SESSION` environment
variable.

## Roadmap

See [`docs/ROADMAP.md`](docs/ROADMAP.md).
