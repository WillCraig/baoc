# Roadmap

Clean-room reimplementation of `scarvalhojr/aoc-cli` in Blood.
See [`../SPEC.md`](../SPEC.md) for goal, non-goals, command surface, auth,
caching, and unblock criteria.

## Phase 0 — Wait for Blood release + syntax rundown

- Blood compiler + standard library source has not been released yet
  (`anomalyco/blood` is a public placeholder as of Dec 12, 2026; source
  expected the week of Dec 14, 2026).
- Read the real syntax / stdlib / docs when they land, focusing on:
  CLI arg parsing, file I/O, env vars, HTTP client (or FFI/shell-out
  decision), exit codes, JSON/HTML handling if any.
- **Blocked:** no implementation work in this phase. No invented Blood
  syntax.

## Phase 1 — Hello-world + project/build setup

- Build a hello-world with the real Blood toolchain on macOS.
- Set up the project/build/run path from the real toolchain.
- Verify the unblock criteria in `SPEC.md` (file I/O + HTTP client, or
  shell-out/FFI decision).

## Phase 2 — `baoc calendar` (no auth needed test)

- First real command: show calendar/stars for a year.
- Usable as a no-auth smoke test of the toolchain + HTTP path, if the
  calendar view is reachable without a session; otherwise stub the
  rendering against sample data first.

## Phase 3 — `baoc download` + `baoc read` (session auth + caching)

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
