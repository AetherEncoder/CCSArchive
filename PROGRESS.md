# Progress

Running log of what's done and what's next. Newest entries at the top. See CONTEXT.md for background.

## Status (2026-12-11)

Every screen in README.md → Features is built and works on `localStorage` data. The Supabase-style theme is applied. Project docs now include shared assistant instructions (`AGENTS.md`), `PRODUCT.md`, `DESIGN.md`, and `FEATURES.md`. There's no automated test suite; changes are checked by hand in the browser.

## Next

- Nothing planned yet. Check `SUGGESTIONS.md` when ready to pick the next improvement (e.g. IndexedDB storage).

## Done

### 2026-12-11: AGENTS.md, PRODUCT.md, and DESIGN.md
- Added `AGENTS.md` combining `CLAUDE.md` with conventions from neighboring projects (token discipline, Asia/Manila progress dates, XSS/DOM escaping, keyboard/modal guards, dual dark-mode CSS blocks, browser verification, `localStorage` safety, and suggested commit messages). Updated `CLAUDE.md` to point to `AGENTS.md` as the single source of truth.
- Added `PRODUCT.md` (with `impeccable` product schema) and `DESIGN.md` documenting the Supabase-inspired tokens and component rules from `css/base/variables.css` and shared stylesheets.
- Synced `CONTEXT.md` and `CRITIQUE.md` references to `AGENTS.md`, `PRODUCT.md`, and `DESIGN.md`. Verified all internal markdown links and token values against the codebase.

### 2026-10-26: Project docs
- Added `CLAUDE.md`, `CONTEXT.md`, `PROGRESS.md`, `SUGGESTIONS.md`, `CRITIQUE.md`, and `FEATURES.md`.

### 2026-10-17: Supabase theme
- Redesigned the tokens in `css/base/variables.css` after Supabase: neutral grays, hairline borders, flat surfaces, small radii, one blue brand color, Geist and Geist Mono.
- Restyled every page and component; the dashboard and deck views got new markup.

### 2026-10-17: Base app
- Decks with basic, fill-in-the-blank and multiple-choice cards, images, bulk paste and CSV/TSV import.
- Study (SM-2), flashcards, quiz (multiple choice, true/false, typed, mixed, lives), match game.
- XP, levels, daily goal, streaks, activity heatmap, per-deck stats.
- JSON backup and restore, `.ccsdeck.json` sharing, CSV export. Light and dark themes, keyboard shortcuts, mobile layout.
