# Pursuit of the Truth Novel Reader

Static web reader for the markdown chapters in:

- `eng-episodes/`
- `burmese-episodes/`

Designed mobile-first (Chrome and Safari on iPhone), and works on desktop too.

## Features

- **Calm reading surface**: a book serif or Inter for English, and five self-hosted Burmese fonts (Padauk, A Ka 08, A Ka 10 Light, Masterpiece Parabaik, A Test Light). Six themes: Auto, Paper, Sepia, E‑Ink, Dusk and Night.
- **Settings (Aa)**: text size, typeface (English) or Burmese font, line spacing, justify, page width (wide screens), auto‑scroll speed. Changing these keeps your place in the text.
- **Language switch**: open the same chapter in English or မြန်မာ at the same position.
- **Contents**: search by title or chapter number, filter by Reading, Bookmarked or Downloaded, and see per‑chapter progress.
- **Immersive mode**: the bars hide while you scroll and come back when you tap the text. Swipe left or right to change chapter.
- **Offline**: download 100 chapters at a time from settings and read them without a connection. You can also add the reader to your Home Screen.
- **Deep links**: the URL hash points at the current chapter, e.g. `reader/#eng-episodes/0001-0100/0012.md`.
- **Keyboard**: `←`/`→` change chapter, `B` toggles a bookmark, `/` opens the contents with search focused.

Reading progress, bookmarks and settings are stored in `localStorage` under the same keys as earlier versions, so existing readers keep their place.

## Run Locally

From the repo root:

```powershell
powershell -ExecutionPolicy Bypass -File .\reader\run_reader.ps1
```

Then open `http://localhost:8000/reader/`.

## Refresh Index Only

```powershell
python .\reader\generate_manifest.py
```

Run this whenever new chapters are added or modified. Chapter names are read from each file's `Title:` line or heading (`Chapter 12: Name`, `အခန်း ၁၂ - Name (English name)`). The deploy workflow regenerates the index automatically.

Fonts live in `fonts/` and are declared at the top of `styles.css`; nothing is loaded from third-party font hosts.

## Releasing

When `app.js`, `styles.css` or `index.html` change, bump `SW_VERSION` in `sw.js` and the matching `?v=` on `styles.css` and `app.js` in `index.html`. The versioned URLs stop a freshly loaded `index.html` from running with a stale cached script or stylesheet.

## Icons

`icons/*.svg` are the sources. The PNGs (`apple-touch-icon.png`, `icon-192.png`, `icon-512.png`, `maskable-512.png`) are rendered from them. iOS needs a PNG Home Screen icon.
