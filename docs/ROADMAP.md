# Roadmap

Clean-room reimplementation of `scarvalhojr/aoc-cli` in Blood.
See [`../SPEC.md`](../SPEC.md) for goal, non-goals, command surface, auth,
caching, and unblock criteria.

## Phase 0 — Wait for Blood release + syntax rundown ✅

- Blood released (blood-lang.org / `anomalyco/blood`); 0.0.19 installed
  and verified 2026-12-22 (`blood test/run/build` hello-world green).
- Syntax/stdlib read for the needed parts: CLI args (`std.os.args`),
  file I/O (`std.sys.Fs`), env vars (`std.sys.Env`), HTTP (`pkg/http`
  `ClientFetch` + `http.DnsLookup`, HTTPS via pre-alpha `pkg/tls`),
  exit codes (`main() -> u8`). No shell-out/FFI needed.

## Phase 1 — Hello-world + project/build setup ✅

- `package.blood` (`baoc`, entry `baoc.main`) + `package.lock` pinning
  `http` at Blood v0.0.19; root-level sources like `bfd`/`bgrep`.
- Build/run path: `blood test`, `blood check`, `blood lint`,
  `blood build -o baoc` (needs Clang 16+; local Zig shim used until
  `clang` is installed on the dev box).

## Phase 2 — `baoc calendar` (no auth needed test) ✅

- First real command: live calendar fetch + per-day stars + totals,
  sorted by day. Works unauthenticated over HTTPS; without a session
  the stars are hidden with a note (public page marks every unlocked
  day complete — verified live).
- Remaining verification: with Will's session, compare `baoc calendar`
  stars against `aoc calendar` for the same year.

## Phase 3 — `baoc download` + `baoc read` (session auth + caching) ← current

Session loading already exists (`aoc.blood`: env beats
`~/.adventofcode.session`, trimmed, never logged); fetch-once caching
under `cache/<year>/day_<DD>/` is next.

- Session auth via `~/.adventofcode.session` / `ADVENT_OF_CODE_SESSION`
  (never logged, never committed).
- Fetch puzzle page/input once, cache under the planned layout
  (`inputs/`, `cache/`), proper `User-Agent` with contact info.
- `baoc read` prints the cached/fetched puzzle description.

## Phase 4 — `baoc submit`

- Submit an answer for day/year/part; print AoC's verdict.
- Guardrails: requires auth, single human-initiated submission, no loops.

## Phase 5 — Packaging / release

- Naming already decided: `baoc` (Blood tools pattern: `bgrep`, `bfd`,
  `bdu`, `bjq`, `bawk`).
- Build/release process from the real Blood toolchain; README usage
  examples verified against the shipped binary.
- Add a LICENSE only when decided separately.
