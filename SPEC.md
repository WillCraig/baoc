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

Mirroring `aoc-cli` 0.12.0 as observed from its `--help` output (Dec 2026):
global options `-d/--day`, `-y/--year`, `-s/--session-file`, `-w/--width`,
`-o/--overwrite`, `-I/--input-only`, `-P/--puzzle-only`, `-i/--input-file`
(default `input`), `-p/--puzzle-file` (default `puzzle.md`),
`-m/--show-html-markup`, `-q/--quiet`, `--debug`, `-h/--help`, `-V/--version`;
commands `calendar` (c), `download` (d), `read` (r, aoc-cli's default),
`submit` (s) `<PART> <ANSWER>`, `private-leaderboard` (p) `<ID>`. Options may
appear before or after the subcommand; `-y2024` and `--year=2024` spellings
work. `baoc` with no command prints usage (exit 2) until the Phase 3 default
`read` lands — a documented deviation from `aoc-cli`.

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
- `--year <YEAR>` selects the year; default is the current (in December) or
  last event year.
- No manual solving or submission; read-only view of progress.
- Fetched live every run (stars change). Without a session the public page
  renders both completion marks on every unlocked day (verified Dec 2026),
  so `baoc` clears the stars and prints a “no session loaded” note instead
  of fake totals. With a session (`~/.adventofcode.session` or env) the
  marks are the reader’s own.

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

Planned (Blood file I/O is `std.sys.Fs`; calendar is fetched live, puzzle
pages/inputs fetch-once in Phase 3):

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

Met on 2026-12-22 against Blood 0.0.19 (`anomalyco/blood`, blood-lang.org):

1. ✅ Released: installer verified (SHA-256 checked) to `~/.blood`, `blood 0.0.19`.
2. ✅ Hello-world (`blood new`) passes `blood test` / `blood run` / `blood build`
   natively on this Linux x86-64 box (Clang needed; a local Zig `zig cc` shim
   stood in until `clang` is installed — not committed).
3. ✅ Stdlib story known: `std.sys.Fs` file I/O, `std.sys.Env` env vars,
   `std.os.args()` CLI args, and `pkg/http` (`http.ClientFetch`, HTTPS via
   `pkg/tls`) cover everything `baoc` needs — no shell-out/FFI required.
   Caveat: Blood TLS/crypto are pre-alpha and unaudited upstream.
4. ✅ Syntax/stdlib read for the needed parts: effects (`needs`/`provide`),
   ownership (`mut`/`move`, views), `@derive`, test stubs
   (`http.Client.Stub`, `std.sys.MemFs`), exit codes via `main() -> u8`.

Implementation started the same day (Phase 1 + `calendar`, Phase 2).
