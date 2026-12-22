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

## Phase 3 — `baoc download` + `baoc read` (session auth + caching) ✅

- Session auth in `aoc-cli` README precedence (explicit file > env >
  home > config-dir), trimmed, never logged/committed.
- Fetch-once files mirroring `aoc-cli` defaults: `puzzle.md` + `input`
  in the working directory (skip-if-exists, `--overwrite` replaces).
- `baoc read` (default command) prints local `puzzle.md` when present,
  else fetches + converts (headings, emphasis, code, link footnotes,
  wrapping). Locked puzzles refused before any fetch.

## Phase 4 — `baoc submit` + `baoc private-leaderboard` ✅

- Submit: single form POST (session required, no retries), redirects
  followed, verdict article printed.
- Private leaderboard: AoC JSON → score-sorted day-column table.

## Phase 5 — Packaging / release ✅ (LICENSE pending separate decision)

- Naming: `baoc` (Blood tools pattern: `bgrep`, `bfd`, `bdu`, `bjq`, `bawk`).
- Build/release: `blood build -o baoc` against pinned Blood 0.0.19
  (`package.blood`/`package.lock`); README build + usage verified
  against the built binary (52 tests, lint exit 0, live smokes).
- Add a LICENSE only when decided separately.

Remaining follow-ups (not blockers): live session comparison for
calendar stars + a real submit/leaderboard round-trip with Will's
cookie; system Clang on the dev box (Zig shim until then); default-day
inference for non-25-day events (2026 has 12).
