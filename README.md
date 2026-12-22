# ARIA source rules

Declarative catalog and extraction rules for ARIA sources that resolve
on the user's own network.

These files are data only: JSON values describing source metadata,
domains, paths, selectors, patterns, and headers. They contain no
programming language, no scripts, and no executable code. ARIA validates
every file against a fixed schema before interpreting it, caches the
last valid copy, and ships bundled fallback copies in the app.

## Layout

- `index.json` — the source catalog. Adding an enabled source here and
  its rules file makes it appear in ARIA search, settings, and the
  player source picker without an app update.
- `rules/<source>.json` — one source's search, details, episode, and
  playback extraction rules.

## Current sources

- `anime3rb` (A3R) — Anime3rb, Arabic hardsub.

## Adding or updating a source

1. Add or edit only JSON files.
2. Increase the integer `version` in every changed file.
3. Keep `schema` unchanged unless the app engine changes with it.
4. Push to `main`; Vercel deploys automatically.

The app rejects unknown schemas, unsafe URLs, unexpected headers, and
invalid selectors or patterns, then keeps using its cached or bundled
catalog and rules. Sources that need JavaScript execution, signed APIs,
or other behavior outside the fixed declarative engine still need app
support; rules alone cannot invent new engine capabilities.
