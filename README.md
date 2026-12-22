# ARIA source rules

Declarative extraction rules for ARIA sources that must resolve on the
user's own network.

These files are data only: JSON values describing domains, paths,
selectors, patterns, and headers. They contain no programming language,
no scripts, and no executable code. ARIA validates every file against a
fixed schema before interpreting it, caches the last valid copy, and
ships a bundled fallback copy in the app.

## Sources

- `rules/anime3rb.json` — Anime3rb (A3R), Arabic hardsub.

## Updating a source

1. Edit only the source's JSON file.
2. Increase its integer `version`.
3. Keep `schema` unchanged unless the app engine changes with it.
4. Push to `main`; Vercel deploys automatically.

The app rejects unknown schemas, unsafe URLs, unexpected headers, and
invalid selectors or patterns, then keeps using its cached or bundled
rules.
