# 2026-12-25 — Add December 2026 films to the Movies page

## Tasks

- Add War Horse, Dune: Part One–Three and The Hunger Games: Sunrise on the
  Reaping. No watch dates given; filed under `## 2026` / `### December`.
  Dune: Part One was already logged under 2021; added again as a rewatch.
- Resident Evil was also requested, but every film in the series is already
  logged (September 2026); held back pending which one was meant.

## Changes

- `docs/_logs/movies.md` — new `### December` section under `## 2026`.
- `docs/_data/movies.json`, `docs/_data/stats.json` — regenerated. Movie count
  440 -> 445.

## Verification

- `python3 scripts/build.py` — clean run.

## TODOs

- New titles have no posters yet; run the `fetch` workflow (target `covers`).
