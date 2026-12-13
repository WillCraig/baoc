# baoc — clean-room spec

## Goal

Reimplement the Advent of Code CLI (`scarvalhojr/aoc-cli`, the Rust `aoc`
tool) from scratch in Blood, covering its core terminal workflow:

- read puzzle descriptions,
- download puzzle input,
- submit answers,
- show the calendar / stars earned.

## Non-goals

- Copying or translating `aoc-cli`'s Rust source (clean-room rule below).
- Solving puzzles, or any automated solving/submission at scale.
- Hammering `adventofcode.com` — no scraping loops, no polling, no
  re-fetching what is already cached.
- A GUI or web UI. `baoc` is a terminal CLI.
- Implementation in any language other than Blood once Blood is released.

## Clean-room rule

Implement from `aoc-cli`'s documented/observed behavior and its README.
Do **not** copy its Rust source code. Where behavior is ambiguous, prefer
the README / `--help` surface and the Advent of Code site's own etiquette.

## Command surface

Mirroring `aoc-cli`; exact flag spelling to be confirmed against aoc-cli's
documented interface during the design issue ("Design: map aoc-cli command
surface (clean-room)").

### `baoc read`

- Print the puzzle description for the requested day/year to stdout.
- `--year <YEAR>`, `--day <DAY>` select the puzzle; defaults should follow
  aoc-cli (current year / current day-of-December behavior — to confirm).
- Fetches the puzzle page at most once; cached thereafter.

### `baoc download`

- Download the puzzle **input** for the requested day/year and save it to
  the cache layout below (and/or stdout, mirroring aoc-cli).
- `--year <YEAR>`, `--day <DAY>` as above.
- If the input is already cached, use the cache and do not re-request.

### `baoc submit`

- Submit an answer for the requested day/year/part.
- `--year <YEAR>`, `--day <DAY>`, plus a part selector / answer argument
  mirroring aoc-cli (exact form to be confirmed in design).
- Print Advent of Code's verdict response (correct / incorrect / etc.)
  to the terminal.
- Requires session auth (see below).

### `baoc calendar`

- Show the Advent calendar for the year: days completed and stars earned.
- `--year <YEAR>` selects the year.
- No manual solving or submission; read-only view of progress.

### Common options

- `--year / --day` on the commands that take a puzzle coordinate.
- Session auth via `~/.adventofcode.session` or `ADVENT_OF_CODE_SESSION`
  (see Auth).
- Puzzle input / page caching on disk (see Caching).

## Auth handling

- Session cookie is read from `~/.adventofcode.session` if present, else
  from the `ADVENT_OF_CODE_SESSION` environment variable.
- The cookie is used only to authenticate requests to `adventofcode.com`.
- **Never log the cookie, never echo it, never commit it.** `.gitignore`
  already covers `.adventofcode.session`, `*.session`, and `.env`.
- Commands that do not need auth (e.g. initial `calendar` test) must work
  without a session present.

## Caching layout

Planned, to be finalized once Blood's file-IO story is known:

- Puzzle inputs and descriptions cached per year/day, fetch-once.
- Cache directories are gitignored (`inputs/`, `cache/` — see `.gitignore`).
- A cached entry is reused instead of re-requesting from
  `adventofcode.com`.

## AoC etiquette

- Fetch each puzzle/input once and cache it; never hammer
  `adventofcode.com`.
- Include a proper `User-Agent` with contact info on every request.
- Respect Advent of Code's usage rules; `baoc` is for a human's own
  account/session only.

## Unblock criteria

No implementation until **all** of the following hold:

1. The Blood compiler + standard library source has been released
   (`anomalyco/blood` is a public placeholder as of Dec 12, 2026; source
   expected the week of Dec 14, 2026).
2. The Blood compiler builds a hello-world on macOS using the real
   toolchain (real syntax, real build/run path — not invented syntax).
3. The stdlib story is known: file I/O + HTTP client coverage, **or** a
   decision to shell out / use FFI for the pieces the stdlib does not
   cover — to be decided from the real release.
4. The real Blood syntax/stdlib/docs have landed and been read through
   for the parts `baoc` needs (CLI args, files, HTTP, env vars, exit
   codes).

Until then: scaffold/spec only, no `.blood` source files.
