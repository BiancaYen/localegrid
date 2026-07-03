# LocaleGrid

A browser-based editor for i18n translation JSON files. Load a folder of locale files (`en.json`, `fr.json`, `ar.json`, …), edit every language side by side, and save back to disk — 100% client-side, no signup, files never leave the browser tab.

**One file, zero dependencies, zero backend.** The entire product is `index.html`.

## Features

- **Grid view** — keys as rows, locales as columns, sticky key column, search across keys and text
- **Missing-translation detection** — red cells, per-locale completion % chips, one-click "copy base"
- **Placeholder linting** — flags cells where `{placeholders}` / `%s` don't match the base locale (catches the classic "translator translated the variable name" bug)
- **Nested JSON** — arbitrary depth, arrays, dots-in-keys, and non-string values all round-trip losslessly (verified against 21 production locale files)
- **RTL support** — Arabic, Farsi, Urdu, Pashto etc. render with `dir="auto"`
- **Save in place** — in Chrome/Edge, "Open folder…" uses the File System Access API so "Save to folder" writes your JSONs back directly; everywhere else, download the edited files
- **Dark/light theme**, edit tracking, unsaved-changes guard, built-in demo

## Run it

Open `index.html` in a browser. That's it.

To develop with live reload: `npx serve .` (folder-open/save requires a secure context: `localhost` or HTTPS).

## Deploy (free)

Any static host works — the whole app is one file:

- **Cloudflare Pages / Netlify**: drag the folder into the dashboard
- **GitHub Pages**: push, enable Pages, done

## Testing

Core logic (flatten/unflatten round-trip, placeholder extraction) is pure-function and was verified against real production locale files across 21 languages including RTL scripts. To re-run: extract the functions between the `flatten` and `loading` section markers in `index.html` and round-trip your own files.
