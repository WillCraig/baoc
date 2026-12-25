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
work. `baoc` with no command defaults to `read`, like `aoc-cli`.

### `baoc read` (default command)

- Print the puzzle description for the requested day/year to stdout.
- Defaults mirror `aoc-cli`: last event year, last unlocked day
  (today's day-of-month in December, else day 25; see the event-length
  note under Auth/known limits below).
- If `puzzle.md` (or `-p` path) exists locally it is printed instead of
  fetching — download first, then read offline. The file is whatever day
  it was downloaded for; `download --overwrite` replaces it.
- Otherwise the public puzzle page is fetched and converted: `##`
  headings, `_emphasis_`, `` `code` ``, lists, indented code blocks,
  `[text][n]` link footnotes, entities decoded, wrapped to
  `--width`/terminal/`$COLUMNS`/80. `-m` passes article HTML through raw.

### `baoc download`

- Save the puzzle description (`puzzle.md`) and input (`input`) for the
  requested day/year to the paths from `-p`/`-i` (parent dirs created).
- Fetch-once: an existing file is kept with **no network request** unless
  `--overwrite`. `-I` input-only, `-P` puzzle-only (both flags = both).
- Input requires a session; the puzzle page is public. Locked puzzles
  are refused before any fetch.

### `baoc submit`

- `baoc submit <1|2> <answer>` for the requested day/year: one form POST
  to the answer endpoint, redirects followed, AoC's verdict article
  printed (correct / wrong / already-solved / wait messages). No retries.
- Requires session auth; a wrong answer still exits 0 (the submission
  succeeded — AoC judged it), matching `aoc-cli` printing the verdict.

### `baoc calendar`

- Show the Advent calendar for the year: days completed and stars earned.
- `--year <YEAR>` selects the year; default is the current (in December) or
  last event year.
- No manual solving or submission; read-only view of progress.
- Fetched live every run (stars change). Without a session the public page
  renders both completion marks on every unlocked day (verified Dec 2026),
  so `baoc` clears the stars and prints a "no session loaded" note instead
  of fake totals. With a session the marks are the reader's own.
- Divergence: `aoc-cli` draws an ASCII tree; `baoc` prints a sorted
  per-day list with totals (same data, plainer rendering).

### `baoc private-leaderboard`

- `baoc private-leaderboard <id>`: fetch the leaderboard JSON and print
  the score-sorted table (one character per day, `*`/`'.'`), with
  `aoc-cli`'s header/legend text. Requires a session. (The group name in
  the title line is not in AoC's JSON; `baoc` uses `aoc-cli`'s wording
  with the event year from the document.)

### Common options

- `--year / --day` on the commands that take a puzzle coordinate.
- Session auth in `aoc-cli` README precedence (see Auth).
- Puzzle input / page files on disk, fetch-once (see Caching).
- Any non-ambiguous command prefix (`cal`, `re`, `su`, ...) like `aoc-cli`.
- Exit codes: 0 success, 1 runtime errors (network/HTTP/locked/no
  session), 2 bad command line.

## Auth handling

Session sources in `aoc-cli` README precedence order (first non-blank wins):

1. `--session-file <PATH>` contents,
2. `ADVENT_OF_CODE_SESSION` environment variable,
3. `~/.adventofcode.session`,
4. config-dir `adventofcode.session` (`$XDG_CONFIG_HOME` or `~/.config`).

- The cookie is used only to authenticate requests to `adventofcode.com`.
- **Never log the cookie, never echo it, never commit it.** `.gitignore`
  already covers `.adventofcode.session`, `*.session`, and `.env`.
- Commands that do not need auth must work without a session: `calendar`
  (stars hidden, see above) and `read` (public puzzle pages). This is a
  deliberate divergence — `aoc-cli` demands a session for every command.
  `download` (input), `submit`, and `private-leaderboard` refuse to run
  without one, before any network traffic.

## Caching layout

Final (mirrors `aoc-cli` defaults rather than the earlier `cache/` sketch):

- Puzzle description: `puzzle.md` in the working directory (`-p` path).
- Puzzle input: `input` in the working directory (`-i` path).
- Both fetch-once: existing files are reused with no re-request unless
  `--overwrite`. `read` prints the local puzzle file when present.
- `calendar` is always fetched live (stars change); nothing is cached.
- `.gitignore` still covers `inputs/` and `cache/` for per-project layouts
  chosen by users via `-i`/`-p`.

Known limit: default-day inference assumes the classic 25-day event. The
2026 event has 12 days, so a bare `baoc` in late December 2026 resolves
to day 22 and 404s — pass `-d` explicitly there (`aoc-cli` probes the
site; `baoc` does not yet).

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
   natively on this Linux x86-64 box (Clang 16+; verified with system
   Clang 23.1.5 + LLD).
3. ✅ Stdlib story known: `std.sys.Fs` file I/O, `std.sys.Env` env vars,
   `std.os.args()` CLI args, and `pkg/http` (`http.ClientFetch`, HTTPS via
   `pkg/tls`) cover everything `baoc` needs — no shell-out/FFI required.
   Caveat: Blood TLS/crypto are pre-alpha and unaudited upstream.
4. ✅ Syntax/stdlib read for the needed parts: effects (`needs`/`provide`),
   ownership (`mut`/`move`, views), `@derive`, test stubs
   (`http.Client.Stub`, `std.sys.MemFs`), exit codes via `main() -> u8`.

Implementation started the same day (Phase 1 + `calendar`, Phase 2).

Upgraded to Blood 0.0.22 on 2026-12-25: `package.lock` re-pinned with
`blood pkg update` (`http`/`schedule`/`tls`/`tls.io` at
`refs/tags/v0.0.22`), 52 tests green, `blood check` clean, own-file
`blood lint` clean, native build and a live unauthenticated
`baoc calendar --year 2024` smoke re-verified. The 0.0.19 notes above
are the original unblock record and are kept as history.
