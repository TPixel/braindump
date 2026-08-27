# CLAUDE.md

## Project Overview

Brain Dump is a single-file personal task/idea management web app. The UI is in Danish. It organizes entries across four categories (Arbejde, Ideer, Personlig, To-do) with tag-based routing, priority levels, and real-time Firebase sync.

## Architecture

The entire application lives in **`index.html`** — a single self-contained HTML file with inline CSS and vanilla JavaScript. There is no build step, no package manager, no framework, and no separate source files.

### Tech Stack

- **HTML5 / CSS3 / vanilla ES5 JavaScript** — no transpilation, no modules
- **Firebase Realtime Database** — persistence and cross-device sync
- **Google Fonts** — Syne (headings), Space Mono (body/monospace)

### Data Model

Global state object `D` holds four arrays keyed by category:

```
D = { arbejde: [...], ideer: [...], personlig: [...], todo: [...] }
```

Each entry: `{ id, date, text, tags: string[], prio: 'low'|'med'|'high', done: boolean }`

### Firebase

- **Database URL**: `https://braindump-tpixel-default-rtdb.europe-west1.firebasedatabase.app`
- `GET /data.json` — fetch all data (also polled every 30s)
- `PUT /data.json` — save entire state
- `normalizeEntries()` handles Firebase returning objects instead of arrays

### Key Globals

| Variable | Purpose |
|----------|---------|
| `D` | All entry data, keyed by category |
| `CP` | Current priority for the quick-dump bar |
| `AP` | Per-card priority state (`{arbejde:'low', ...}`) |
| `KEYS` | `['arbejde','ideer','personlig','todo']` |
| `TM` | Tag-to-category routing map |

### Tag Routing

Hashtags in input text route entries to categories via the `TM` map:

- **arbejde**: `#projekt #opgave #mode #kunde`
- **ideer**: `#ide #ideer #produkt #koncept #kreativ`
- **personlig**: `#laer #bog #maal #vane`
- **todo**: `#todo #kob #ring #tjek #nu`

Unrecognized tags default to `arbejde`.

### Rendering

Stateless DOM rendering — `renderAll()` calls `renderCard(key)` for each category, which rebuilds the entry list from `D[key]`. Event delegation via `data-act` attributes on clickable elements handles toggle/delete actions.

## Development Workflow

1. Edit `index.html` directly
2. Open in a browser to test (no dev server needed)
3. Commit and push

There are no tests, no linter, no CI/CD pipeline, and no build commands.

## Conventions

- **Single-file rule**: all markup, styles, and logic stay in `index.html`
- **ES5 JavaScript**: use `var`, `function`, `.forEach()`, `.indexOf()` — no arrow functions, no `let`/`const`, no template literals, no destructuring
- **Inline CSS**: styles live in the `<style>` block, not external files
- **CSS custom properties** on `:root` for theming (dark theme only)
- **Danish UI text**: all user-facing strings are in Danish
- **No external dependencies** beyond Firebase REST API and Google Fonts
- **DOM creation**: use `document.createElement` for entries, not innerHTML (except for meta spans within entries)
- **ID naming**: elements use `id="prefix-category"` pattern (e.g., `list-arbejde`, `cnt-todo`, `in-personlig`)

## Category Color Scheme

| Category | CSS Variable | Color |
|----------|-------------|-------|
| Arbejde | `--arbejde` | `#c8a96e` (gold) |
| Ideer | `--ideer` | `#6eb5c8` (blue) |
| Personlig | `--personlig` | `#8ec87a` (green) |
| To-do | `--todo` | `#c87a8e` (pink) |

## Common Pitfalls

- Firebase can return objects instead of arrays — always use `normalizeEntries()` when reading data
- Entry IDs are generated with `Date.now() + Math.random()` — compare with `String()` coercion
- `tags` on an entry can be undefined from old data — guard with `Array.isArray(e.tags)`
- The `sortD()` function must be called after any mutation to maintain done-items-last and priority ordering
- Every data mutation should end with `renderAll()` or `renderCard(key)` followed by `fbSave()`
