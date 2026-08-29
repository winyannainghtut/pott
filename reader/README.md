# Novel Reader

Static local website for reading markdown chapters from:

- `eng-episodes/`
- `burmese-episodes/`

## Design

Minimalist, typography-first reading UI tuned for Burmese text on mobile:

- Self-hosted fonts in `fonts/` (Padauk for Burmese body text, Inter for UI) — no
  network dependency, so typography survives offline. See `fonts/OFL.txt`.
- Burmese chapters (`lang="my"`) get extra line height for stacked diacritics and
  book-style justified text automatically.
- On mobile, reader settings open as a bottom sheet and navigation lives in a
  floating bottom bar; chapters open without the `Title:` / `Body:` file scaffolding.

## Run

From the repo root:

```powershell
powershell -ExecutionPolicy Bypass -File .\reader\run_reader.ps1
```

Then open `http://localhost:8000/reader/`.

## Refresh index only

```powershell
python .\reader\generate_manifest.py
```

Run this after adding or removing chapter files.
