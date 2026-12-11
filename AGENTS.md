# Working in CCSArchive

Shared instructions for all assistants working in `CCSArchive`. Adapted from `CLAUDE.md` and the neighboring `Wallet`, `ToDoApp`, `NFCAttendanceSystem`, `Phone-Server`, and `Android-Customization` workflows. `CLAUDE.md` points here so every assistant follows one source of truth.

## Start with context

- Read [CONTEXT.md](CONTEXT.md) and the latest entry in [PROGRESS.md](PROGRESS.md) before starting work.
- Check [PRODUCT.md](PRODUCT.md) for product direction and constraints, and [SUGGESTIONS.md](SUGGESTIONS.md) before proposing or adding any feature (especially **Won't include**).
- Read [FEATURES.md](FEATURES.md) when planning feature work or verifying behavior. Keep [README.md](README.md) (short list) and [FEATURES.md](FEATURES.md) (detailed list) in sync.
- Read [DESIGN.md](DESIGN.md) and `css/base/variables.css` before any UI change.
- Update this file whenever new project conventions or gotchas are established.

## Minimize token use

- Read only the files and sections relevant to the task; use targeted searches instead of dumping whole files.
- Reuse context already read in the session.
- Keep plans, code changes, docs, and replies concise and focused on what was asked. Avoid unrelated refactors.

## Tech stack and hard constraints

- **Plain HTML, CSS, and JavaScript (ES modules) only:** no framework, no build step, no npm dependencies, no `package.json`, and no AI features. Do not add any of these unless the owner explicitly asks.
- **Keep secrets and personal data out of the repo:** never commit backups, exported decks, or screenshots of the owner's real study data.

## Architecture and code conventions

- **Storage boundary (`js/data/db.js`):** `js/data/db.js` is the only file that touches `localStorage`. Everything else goes through `js/data/*`. Values returned by `read()` are cached and shared in memory — never mutate them in place; build a new array/object and `write()` it back.
- **Backwards-compatible data model:** changes to deck, card, review, or settings fields must keep old saved `localStorage` data and old JSON backup / `.ccsdeck.json` files loading cleanly. Handle missing fields with defaults, and update `js/data/backup.js`, `js/data/settings.js` (if settings change), and the **Data model** section of [README.md](README.md).
- **Pure services (`js/services/`):** SRS, quiz building, XP/streaks, search, and importers must stay pure logic with zero DOM or storage access.
- **View lifecycle (`js/router.js`, `js/views/`):** every view is a `(root, { params, query })` function that renders into `root` and returns a cleanup function called before the next route renders. Always remove window/document event listeners, timers, and swipe handlers in cleanup. Use `setLeaveGuard()` for unsaved-changes prompts.
- **DOM and XSS safety (`js/utils/dom.js`):** always pass user-supplied text through `escapeHTML()` before interpolating into HTML strings (`innerHTML` or `createEl(..., { html })`), or pass strings as plain children to `createEl()`.
- **Keyboard and dialog hygiene:** guard page-level keyboard shortcuts with `isTypingTarget(event.target)` and `isModalOpen()` so shortcuts never fire inside inputs or behind an open `<dialog>`.
- **Stylesheets and design tokens:** `css/main.css` is the only linked stylesheet and `@import`s the rest. Follow [DESIGN.md](DESIGN.md) and use the tokens in `css/base/variables.css` — never hard-code colors. Dark-theme tokens are mirrored in **both** `@media (prefers-color-scheme: dark) { :root:not([data-theme="light"]) }` and `:root[data-theme="dark"]` in `css/base/variables.css`; always update both blocks together.
- **UI design and polish:** use the `impeccable` skill for UI design work. Use [CRITIQUE.md](CRITIQUE.md) when asked to polish the UI (screenshot → reviewer subagent → fix until ≥90/100, polish only while keeping the design intact), and add a line under its **Past runs** after each run.

## Verification and local data safety

- **Protect the owner's `localStorage` data:** all app data lives in `localStorage` under `ccsarchive:*` keys, and studying writes reviews, XP, and streaks. Never leave permanent changes in the owner's data. Test in a fresh/private browser profile or Playwright context — or export a backup from Settings first — and remove all test decks, cards, and reviews afterwards.
- **Test in a served browser:** ES modules do not load from `file://`. Serve the folder (`python -m http.server 5173`, then open `http://localhost:5173`), check the browser console for zero errors, and click through every screen your change touches in **both light and dark themes** and at **desktop and phone (`390×844`) widths**. Stop the local server when done.
- **Be honest about verification:** distinguish planned, applied, and verified work. Report what was actually checked and anything that could not be verified. For documentation-only changes, verify internal links and confirm claims match the actual codebase.

## Documentation, Git, and handoff

- **Update [PROGRESS.md](PROGRESS.md)** after meaningful work: newest entries first, dated in `Asia/Manila`. Record what changed, what was verified, and what remains open.
- **Update [CONTEXT.md](CONTEXT.md)** when architecture, layout, or technical conventions change; update [PRODUCT.md](PRODUCT.md) for product decisions; update [DESIGN.md](DESIGN.md) when tokens or visual rules change.
- **Record rejected features in [SUGGESTIONS.md](SUGGESTIONS.md):** only move an option under **Won't include** when the owner explicitly decides against it.
- **Never run Git operations** (staging, committing, pushing, resetting, branching) unless the owner explicitly instructs you to.
- **End responses cleanly:** summarize what changed, what was verified, and any open items, and include a short suggested commit message at the end when useful (without creating a commit).
